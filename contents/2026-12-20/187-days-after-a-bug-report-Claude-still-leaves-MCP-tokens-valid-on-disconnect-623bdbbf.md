---
source: "https://github.com/anthropics/claude-ai-mcp/issues/451"
hn_url: "https://news.ycombinator.com/item?id=50972393"
title: "187 days after a bug report, Claude still leaves MCP tokens valid on disconnect"
article_title: "Access token not revoked on disconnect · Issue #451 · anthropics/claude-ai-mcp · GitHub"
image: "https://opengraph.githubassets.com/35fc5484e82eba2fbf8c04b46a06776429de34f63fe592d49e51740e56817ece/anthropics/claude-ai-mcp/issues/451"
author: "rekoros"
captured_at: "2026-12-20T01:42:24Z"
capture_tool: "hn-digest"
hn_id: 50972393
score: 1
comments: 1
posted_at: "2026-12-20T01:27:57Z"
tags:
  - hacker-news
---

# 187 days after a bug report, Claude still leaves MCP tokens valid on disconnect

- HN: [50972393](https://news.ycombinator.com/item?id=50972393)
- Source: [github.com](https://github.com/anthropics/claude-ai-mcp/issues/451)
- Score: 1
- Comments: 1
- Posted: 2026-12-20T01:27:57Z

## Translation

Title: 187 days after a bug report, Claude still leaves MCP tokens valid on disconnect
Article title: Access token not revoked on disconnect · Issue #451 · anthropics/claude-ai-mcp · GitHub
Description: MCP server URL https://private.mcp.yet.in.dev/ Where does the issue occur? Other Transport used streamable-http Client registration type OpenID Connect Discovery (OIDC) SSE only: Does your server return the expected status code for POST ...

Article text:
Access token not revoked on disconnect · Issue #451 · anthropics/claude-ai-mcp · GitHub
Skip to content
Navigation Menu
Sign in Products Platform GitHub Repository hosting, code review, and collaboration
Copilot AI coding agent for tasks, projects, and automated work
Build & Ship Actions CI/CD and automation
Code Quality Quality analysis, fixes, and enforcement
Codespaces Cloud development environments
Secure Code Security Vulnerability detection and remediation
Secret Protection Secret scanning and leak prevention
Developers Learn Documentation
Changelog Changelog Your source for the latest features, improvements, and fixes across GitHub products, all in one place.
Businesses By Stage Enterprises
Add-ons GitHub Advanced Security Enterprise-grade code security
Copilot for business Enterprise-grade AI features
Premium Support Enterprise-grade 24/7 support
Resources Learn & Connect Documentation
GitHub Universe GitHub Universe The event for developers, by developers — talks, workshops, and what’s next for GitHub.
Search / Sign in Sign up Appearance settings
You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
{{ message }}
anthropics
Access token not revoked on disconnect #451
Copy link New issue Copy link Open Open Access token not revoked on disconnect #451 Copy link Labels auth bug Something isn't working server-developer-report Description
Issue body actions MCP server URL
https://private.mcp.yet.in.dev/
OpenID Connect Discovery (OIDC)
SSE only: Does your server return the expected status code for POST requests?
Not applicable (my server does not use SSE)
When did you last reproduce this?
Access token not revoked on disconnect.
openid-configuration defines revocation_endpoint.
Expected behavior
I expect it to be called when I disconnect the MCP server. It is not.
PRR24 added bug Something isn't working server-developer-report auth on Jun 16, 2026
Ben-Home commented on Jun 16, 2026
More actions Good catch. This is important for security compliance — orphaned access tokens that survive a disconnect create a window where the server still trusts a token the user believes is dead.
The MCP specification (2024-11-05) requires that clients call the revocation_endpoint from the authorization server metadata when a session is terminated. RFC 7009 defines the standard revocation flow — the client should POST to revocation_endpoint with token=<access_token> and token_type_hint=access_token .
Claude Code probably skips the revocation step on disconnect because:
The revocation endpoint is discovered during OAuth setup but never stored/cached for the disconnect path
The disconnect handler tears down the transport before the revocation POST can complete (race condition)
The revocation is only triggered on explicit "Revoke Access" but not on session disconnect
Testing approach from the server side:
Watch your revocation endpoint logs when clicking "Disconnect" — if you see zero hits, the request is never sent. If you see hits but the token isn't actually revoked, the token value in the POST body may be incorrect (wrong field name, wrong encoding).
We run MCP OAuth servers that handle token revocation and can confirm the expected lifecycle. Happy to help verify the server-side behavior if needed.
Feroz-ZentelAI commented on Nov 2, 2026
More actions Reproduced on 2026-11-02 (07:28 UTC) with claude.ai web, a remote MCP server (streamable-http) and Dynamic Client Registration. The same connector is also used from Claude Code.
Our authorization server advertises revocation_endpoint with revocation_endpoint_auth_methods_supported: ["none"] in /.well-known/oauth-authorization-server .
We clicked Disconnect in Settings → Connectors and checked the authorization server's HTTP logs for that minute. No request reached the revocation endpoint, or any other endpoint.
Neither token was revoked: not the access token, and not the refresh token. The refresh token is the one that matters, because it outlives the session.
On the next Connect , Claude registers a new client (RFC 7591) and runs a new authorization. The previous grant is left behind on the server, still live.
The effect for organizations: an identity provider's "connected apps" or audit view keeps listing Claude as connected after the person disconnected it, and there's no way to tell it apart from a connection still in use.
Requested behaviour: on Disconnect, POST the refresh token (and the access token, if wanted) to the advertised revocation_endpoint per RFC 7009. Our server already ends the grant when that happens, so nothing else would be needed on the server side.
mustafa3rsan commented on Nov 5, 2026
More actions We see the same thing with claude.ai web and Desktop against our remote MCP server (streamable-http, Dynamic Client Registration).
/.well-known/oauth-authorization-server advertises revocation_endpoint (RFC 7009) with revocation_endpoint_auth_methods_supported: ["none", "client_secret_post", "client_secret_basic"] .
When we click Disconnect in Settings → Connectors, nothing reaches /oauth/revoke . The access token and refresh token both stay valid. The grant also stays listed on our side until the user revokes it manually in our UI.
Each reconnect registers a new DCR client, so every disconnect/connect cycle leaves one more live grant behind.
The endpoint itself works. claude mcp logout in Claude Code calls it and the token is revoked (see claude mcp remove and a client update leave a remote MCP server's OAuth grant alive at the provider; claude mcp logout revokes it claude-code#105134 ).
From the web, a user has no way to invalidate their own token. Expected: on Disconnect, claude.ai should POST the refresh token (and access token) to the advertised revocation_endpoint .
gerardcastell commented on Nov 19, 2026
More actions Another data point, reproduced on claude.ai web on 19 Nov 2026.
Authorization server: Amazon Cognito, public client with PKCE, token revocation enabled.
Cognito publishes metadata only through OpenID discovery ( {issuer}/.well-known/openid-configuration ), and that document lists revocation_endpoint .
The MCP server's protected-resource metadata names the Cognito issuer.
claude.ai refreshed the token normally, which is visible in Cognito's CloudTrail log as Token_POST from Anthropic's address range.
I clicked Disconnect on the custom connector.
Over the next 20 minutes, CloudTrail showed no Revoke_POST , and no other call from claude.ai.
So the refresh token stays valid at the authorization server until it expires.
A related question for Anthropic: does Disconnect at least delete the stored access and refresh tokens on Anthropic's side, and if so, how quickly? That would let connector owners tell their users what signing out actually does.
More actions Independently reproduced this today, December 20, 2026
Our OAuth server advertises a working revocation_endpoint . After clicking Disconnect in Claude:
No revocation request reached our server
Both access and refresh tokens remained valid
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

MCP server URL https://private.mcp.yet.in.dev/ Where does the issue occur? Other Transport used streamable-http Client registration type OpenID Connect Discovery (OIDC) SSE only: Does your server return the expected status code for POST ...

Access token not revoked on disconnect · Issue #451 · anthropics/claude-ai-mcp · GitHub
Skip to content
Navigation Menu
Sign in Products Platform GitHub Repository hosting, code review, and collaboration
Copilot AI coding agent for tasks, projects, and automated work
Build & Ship Actions CI/CD and automation
Code Quality Quality analysis, fixes, and enforcement
Codespaces Cloud development environments
Secure Code Security Vulnerability detection and remediation
Secret Protection Secret scanning and leak prevention
Developers Learn Documentation
Changelog Changelog Your source for the latest features, improvements, and fixes across GitHub products, all in one place.
Businesses By Stage Enterprises
Add-ons GitHub Advanced Security Enterprise-grade code security
Copilot for business Enterprise-grade AI features
Premium Support Enterprise-grade 24/7 support
Resources Learn & Connect Documentation
GitHub Universe GitHub Universe The event for developers, by developers — talks, workshops, and what’s next for GitHub.
Search / Sign in Sign up Appearance settings
You signed in with another tab or window. Reload to refresh your session.
You signed out in another tab or window. Reload to refresh your session.
You switched accounts on another tab or window. Reload to refresh your session.
Dismiss alert
{{ message }}
anthropics
Access token not revoked on disconnect #451
Copy link New issue Copy link Open Open Access token not revoked on disconnect #451 Copy link Labels auth bug Something isn't working server-developer-report Description
Issue body actions MCP server URL
https://private.mcp.yet.in.dev/
OpenID Connect Discovery (OIDC)
SSE only: Does your server return the expected status code for POST requests?
Not applicable (my server does not use SSE)
When did you last reproduce this?
Access token not revoked on disconnect.
openid-configuration defines revocation_endpoint.
Expected behavior
I expect it to be called when I disconnect the MCP server. It is not.
PRR24 added bug Something isn't working server-developer-report auth on Jun 16, 2026
Ben-Home commented on Jun 16, 2026
More actions Good catch. This is important for security compliance — orphaned access tokens that survive a disconnect create a window where the server still trusts a token the user believes is dead.
The MCP specification (2024-11-05) requires that clients call the revocation_endpoint from the authorization server metadata when a session is terminated. RFC 7009 defines the standard revocation flow — the client should POST to revocation_endpoint with token=<access_token> and token_type_hint=access_token .
Claude Code probably skips the revocation step on disconnect because:
The revocation endpoint is discovered during OAuth setup but never stored/cached for the disconnect path
The disconnect handler tears down the transport before the revocation POST can complete (race condition)
The revocation is only triggered on explicit "Revoke Access" but not on session disconnect
Testing approach from the server side:
Watch your revocation endpoint logs when clicking "Disconnect" — if you see zero hits, the request is never sent. If you see hits but the token isn't actually revoked, the token value in the POST body may be incorrect (wrong field name, wrong encoding).
We run MCP OAuth servers that handle token revocation and can confirm the expected lifecycle. Happy to help verify the server-side behavior if needed.
Feroz-ZentelAI commented on Nov 2, 2026
More actions Reproduced on 2026-11-02 (07:28 UTC) with claude.ai web, a remote MCP server (streamable-http) and Dynamic Client Registration. The same connector is also used from Claude Code.
Our authorization server advertises revocation_endpoint with revocation_endpoint_auth_methods_supported: ["none"] in /.well-known/oauth-authorization-server .
We clicked Disconnect in Settings → Connectors and checked the authorization server's HTTP logs for that minute. No request reached the revocation endpoint, or any other endpoint.
Neither token was revoked: not the access token, and not the refresh token. The refresh token is the one that matters, because it outlives the session.
On the next Connect , Claude registers a new client (RFC 7591) and runs a new authorization. The previous grant is left behind on the server, still live.
The effect for organizations: an identity provider's "connected apps" or audit view keeps listing Claude as connected after the person disconnected it, and there's no way to tell it apart from a connection still in use.
Requested behaviour: on Disconnect, POST the refresh token (and the access token, if wanted) to the advertised revocation_endpoint per RFC 7009. Our server already ends the grant when that happens, so nothing else would be needed on the server side.
mustafa3rsan commented on Nov 5, 2026
More actions We see the same thing with claude.ai web and Desktop against our remote MCP server (streamable-http, Dynamic Client Registration).
/.well-known/oauth-authorization-server advertises revocation_endpoint (RFC 7009) with revocation_endpoint_auth_methods_supported: ["none", "client_secret_post", "client_secret_basic"] .
When we click Disconnect in Settings → Connectors, nothing reaches /oauth/revoke . The access token and refresh token both stay valid. The grant also stays listed on our side until the user revokes it manually in our UI.
Each reconnect registers a new DCR client, so every disconnect/connect cycle leaves one more live grant behind.
The endpoint itself works. claude mcp logout in Claude Code calls it and the token is revoked (see claude mcp remove and a client update leave a remote MCP server's OAuth grant alive at the provider; claude mcp logout revokes it claude-code#105134 ).
From the web, a user has no way to invalidate their own token. Expected: on Disconnect, claude.ai should POST the refresh token (and access token) to the advertised revocation_endpoint .
gerardcastell commented on Nov 19, 2026
More actions Another data point, reproduced on claude.ai web on 19 Nov 2026.
Authorization server: Amazon Cognito, public client with PKCE, token revocation enabled.
Cognito publishes metadata only through OpenID discovery ( {issuer}/.well-known/openid-configuration ), and that document lists revocation_endpoint .
The MCP server's protected-resource metadata names the Cognito issuer.
claude.ai refreshed the token normally, which is visible in Cognito's CloudTrail log as Token_POST from Anthropic's address range.
I clicked Disconnect on the custom connector.
Over the next 20 minutes, CloudTrail showed no Revoke_POST , and no other call from claude.ai.
So the refresh token stays valid at the authorization server until it expires.
A related question for Anthropic: does Disconnect at least delete the stored access and refresh tokens on Anthropic's side, and if so, how quickly? That would let connector owners tell their users what signing out actually does.
More actions Independently reproduced this today, December 20, 2026
Our OAuth server advertises a working revocation_endpoint . After clicking Disconnect in Claude:
No revocation request reached our server
Both access and refresh tokens remained valid
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
