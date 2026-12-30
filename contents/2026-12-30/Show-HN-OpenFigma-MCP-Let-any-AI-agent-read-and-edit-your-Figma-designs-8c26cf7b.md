---
source: "https://github.com/mishafyi/OpenFigma-MCP"
hn_url: "https://news.ycombinator.com/item?id=51112264"
title: "Show HN: OpenFigma MCP – Let any AI agent read and edit your Figma designs"
article_title: "GitHub - mishafyi/OpenFigma-MCP: 🎨 Let Claude Code, Cursor or any AI agent read and edit your Figma designs. Open-source MCP server + Figma plugin. · GitHub"
image: "https://repository-images.githubusercontent.com/1477078749/06910d10-f357-4d5f-9c9e-6c7dc9ad9ba3"
author: "mishazero"
captured_at: "2026-12-30T00:08:46Z"
capture_tool: "hn-digest"
hn_id: 51112264
score: 2
comments: 0
posted_at: "2026-12-30T00:04:17Z"
tags:
  - hacker-news
---

# Show HN: OpenFigma MCP – Let any AI agent read and edit your Figma designs

- HN: [51112264](https://news.ycombinator.com/item?id=51112264)
- Source: [github.com](https://github.com/mishafyi/OpenFigma-MCP)
- Score: 2
- Comments: 0
- Posted: 2026-12-30T00:04:17Z

## Translation

Title: Show HN: OpenFigma MCP – Let any AI agent read and edit your Figma designs
Article title: GitHub - mishafyi/OpenFigma-MCP: 🎨 Let Claude Code, Cursor or any AI agent read and edit your Figma designs. Open-source MCP server + Figma plugin. · GitHub
Description: 🎨 Let Claude Code, Cursor or any AI agent read and edit your Figma designs. Open-source MCP server + Figma plugin. - mishafyi/OpenFigma-MCP

Article text:
GitHub - mishafyi/OpenFigma-MCP: 🎨 Let Claude Code, Cursor or any AI agent read and edit your Figma designs. Open-source MCP server + Figma plugin. · GitHub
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
mishafyi
Notifications You must be signed in to change notification settings
Star 4 ( 4 ) You must be signed in to star a repository
🎨 Let Claude Code, Cursor or any AI agent read and edit your Figma designs. Open-source MCP server + Figma plugin.
www.npmjs.com/package/@mishafyi/openfigma-mcp Topics
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
24 Commits 24 Commits Folders and files
.claude-plugin .claude-plugin .github/ workflows .github/ workflows agent-plugin agent-plugin assets assets kits kits scripts scripts skills/ openfigma skills/ openfigma src src .gitignore .gitignore .mcp.json .mcp.json AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md LICENSE LICENSE README-ja.md README-ja.md README-ko.md README-ko.md README-zh-CN.md README-zh-CN.md README.md README.md bun.lock bun.lock gemini-extension.json gemini-extension.json package.json package.json server.json server.json tsconfig.json tsconfig.json tsup.config.ts tsup.config.ts View all files Repository files navigation
Let Claude Code, Cursor or any AI agent read and edit your Figma files.
An MCP server and a plugin for the Figma desktop app. Your agent reads a design to code it, draws new screens and edits
them with you, in Figma and FigJam. No API key, and Figma's free plan is enough.
Add the server to your agent. In Claude Code ( other clients ):
claude mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp
Save the plugin in the folder OpenFigma plugin in your home folder. From then on the server updates it:
npx -y @mishafyi/openfigma-mcp plugin
Import it once. In the Figma desktop app, open a file, choose Plugins → Development → Import plugin from
manifest… and pick manifest.json in that folder.
Run it with Plugins → Development → OpenFigma MCP . Its window shows which agent sessions can edit the file:
Ask your agent , with the file's link:
List the components on the Buttons page of https://www.figma.com/design/…
A plugin stops when its file closes, so run it again after reopening the file. On a Mac your agent can do that with
open_file , once you allow its app in System Settings › Privacy & Security › Accessibility.
Read what a design is made of: components with their properties, styles and variables by name, auto layout, text
Draw a whole screen in one call, or frames, shapes, text, SVGs and images one by one
Edit fills, gradients, effects (Liquid Glass too), auto layout, component properties, and text in bulk
Follow a design system : each page's components with their documentation links, and a guide to Apple's iOS 27 kit
Annotate and export : Figma's annotations, prototype links as connector lines, PNG, JPG, SVG and PDF
Work in several files at once , one per session
Describe the selected frame: its layout, styles and components.
Draw a settings screen with the components of this file.
Switch every button on this page to its Secondary variant.
Replace the placeholder text on this screen with real copy.
Export the selected frame as a PNG at 2x.
Works well with : Apple Docs 2.0 MCP , which reads Apple's guidelines and API docs, and OpenDesign MCP , which finds ready-made components.
codex mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp
opencode mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp
amp mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp
cline mcp add OpenFigma-MCP --yes -- npx -y @mishafyi/openfigma-mcp
pi mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp
agy mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp # Antigravity
Clients with a configuration file take this:
{
"mcpServers" : {
"OpenFigma-MCP" : {
"command" : " npx " ,
"args" : [ " -y " , " @mishafyi/openfigma-mcp " ]
}
}
}
Client
File
Claude Desktop
macOS: ~/Library/Application Support/Claude/claude_desktop_config.json
Windows: %APPDATA%\Claude\claude_desktop_config.json
Cursor
~/.cursor/mcp.json
VS Code
.mcp.json in the workspace
Zed
settings.json , with context_servers in place of mcpServers
npx skills add mishafyi/OpenFigma-MCP adds a skill with the tools' best use.
68 tools. Your agent gets each one's description from the server.
Six prompts guide longer jobs: design_strategy , read_design_strategy , text_replacement_strategy , annotation_conversion_strategy , swap_overrides_instances , reaction_to_connector_strategy
Agent session ←(stdio)→ MCP server, first free port from 3155 to 3164 ←(WebSocket)→ Figma plugin, one per open file
Each session starts its own server, up to ten at a time, and the plugin finds them all by itself. join_channel ties a
session to a file by its link or name. Server and plugin talk only on your computer, with no relay in between.
Anonymous events go to the project's Google Analytics: one when the server starts, one for each call and each prompt, and a
second one if it fails. An event holds the name of the tool or prompt, whether it worked, the kind of failure, how long it took
and the answer's size; the versions of the server, your client and Node.js; the operating system, CPU architecture, time zone
and language; and a random install ID, kept in ~/.config/openfigma-mcp/install-id . It never holds a call's arguments, its
answer or an error's text, and Google Analytics doesn't log IP addresses.
To turn this off, set DO_NOT_TRACK=1 or OPENFIGMA_MCP_TELEMETRY=0 in the server's environment ( env in its MCP
configuration). The plugin counts only its openings; a switch in its About tab turns that off.
How Google uses this data
git clone https://github.com/mishafyi/OpenFigma-MCP.git && cd OpenFigma-MCP
bun install
bun run build # the server, into dist/
bun run build:plugin # the plugin's window, src/plugin/ui.html
bun test
claude mcp add OpenFigma-MCP -- bun " $PWD /src/server/server.ts " # your clone in place of the npm package
AGENTS.md explains the code, the checks in a real file and the releases. Issues and pull requests are welcome.
OpenFigma MCP is a fork of Talk to Figma MCP by
sonnylazuardi . It keeps all 44 tools and adds 24, needs no relay or channel name, finishes
long commands while Figma is hidden, and passes on Figma's own error messages.
dusskapark contributed the original's bulk text replacement and override copying. The plugin's
window uses @create-figma-plugin/ui .
MIT . Not affiliated with Figma, Inc.
🎨 Let Claude Code, Cursor or any AI agent read and edit your Figma designs. Open-source MCP server + Figma plugin.
www.npmjs.com/package/@mishafyi/openfigma-mcp Topics
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

🎨 Let Claude Code, Cursor or any AI agent read and edit your Figma designs. Open-source MCP server + Figma plugin. - mishafyi/OpenFigma-MCP

GitHub - mishafyi/OpenFigma-MCP: 🎨 Let Claude Code, Cursor or any AI agent read and edit your Figma designs. Open-source MCP server + Figma plugin. · GitHub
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
mishafyi
Notifications You must be signed in to change notification settings
Star 4 ( 4 ) You must be signed in to star a repository
🎨 Let Claude Code, Cursor or any AI agent read and edit your Figma designs. Open-source MCP server + Figma plugin.
www.npmjs.com/package/@mishafyi/openfigma-mcp Topics
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
24 Commits 24 Commits Folders and files
.claude-plugin .claude-plugin .github/ workflows .github/ workflows agent-plugin agent-plugin assets assets kits kits scripts scripts skills/ openfigma skills/ openfigma src src .gitignore .gitignore .mcp.json .mcp.json AGENTS.md AGENTS.md CLAUDE.md CLAUDE.md LICENSE LICENSE README-ja.md README-ja.md README-ko.md README-ko.md README-zh-CN.md README-zh-CN.md README.md README.md bun.lock bun.lock gemini-extension.json gemini-extension.json package.json package.json server.json server.json tsconfig.json tsconfig.json tsup.config.ts tsup.config.ts View all files Repository files navigation
Let Claude Code, Cursor or any AI agent read and edit your Figma files.
An MCP server and a plugin for the Figma desktop app. Your agent reads a design to code it, draws new screens and edits
them with you, in Figma and FigJam. No API key, and Figma's free plan is enough.
Add the server to your agent. In Claude Code ( other clients ):
claude mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp
Save the plugin in the folder OpenFigma plugin in your home folder. From then on the server updates it:
npx -y @mishafyi/openfigma-mcp plugin
Import it once. In the Figma desktop app, open a file, choose Plugins → Development → Import plugin from
manifest… and pick manifest.json in that folder.
Run it with Plugins → Development → OpenFigma MCP . Its window shows which agent sessions can edit the file:
Ask your agent , with the file's link:
List the components on the Buttons page of https://www.figma.com/design/…
A plugin stops when its file closes, so run it again after reopening the file. On a Mac your agent can do that with
open_file , once you allow its app in System Settings › Privacy & Security › Accessibility.
Read what a design is made of: components with their properties, styles and variables by name, auto layout, text
Draw a whole screen in one call, or frames, shapes, text, SVGs and images one by one
Edit fills, gradients, effects (Liquid Glass too), auto layout, component properties, and text in bulk
Follow a design system : each page's components with their documentation links, and a guide to Apple's iOS 27 kit
Annotate and export : Figma's annotations, prototype links as connector lines, PNG, JPG, SVG and PDF
Work in several files at once , one per session
Describe the selected frame: its layout, styles and components.
Draw a settings screen with the components of this file.
Switch every button on this page to its Secondary variant.
Replace the placeholder text on this screen with real copy.
Export the selected frame as a PNG at 2x.
Works well with : Apple Docs 2.0 MCP , which reads Apple's guidelines and API docs, and OpenDesign MCP , which finds ready-made components.
codex mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp
opencode mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp
amp mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp
cline mcp add OpenFigma-MCP --yes -- npx -y @mishafyi/openfigma-mcp
pi mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp
agy mcp add OpenFigma-MCP -- npx -y @mishafyi/openfigma-mcp # Antigravity
Clients with a configuration file take this:
{
"mcpServers" : {
"OpenFigma-MCP" : {
"command" : " npx " ,
"args" : [ " -y " , " @mishafyi/openfigma-mcp " ]
}
}
}
Client
File
Claude Desktop
macOS: ~/Library/Application Support/Claude/claude_desktop_config.json
Windows: %APPDATA%\Claude\claude_desktop_config.json
Cursor
~/.cursor/mcp.json
VS Code
.mcp.json in the workspace
Zed
settings.json , with context_servers in place of mcpServers
npx skills add mishafyi/OpenFigma-MCP adds a skill with the tools' best use.
68 tools. Your agent gets each one's description from the server.
Six prompts guide longer jobs: design_strategy , read_design_strategy , text_replacement_strategy , annotation_conversion_strategy , swap_overrides_instances , reaction_to_connector_strategy
Agent session ←(stdio)→ MCP server, first free port from 3155 to 3164 ←(WebSocket)→ Figma plugin, one per open file
Each session starts its own server, up to ten at a time, and the plugin finds them all by itself. join_channel ties a
session to a file by its link or name. Server and plugin talk only on your computer, with no relay in between.
Anonymous events go to the project's Google Analytics: one when the server starts, one for each call and each prompt, and a
second one if it fails. An event holds the name of the tool or prompt, whether it worked, the kind of failure, how long it took
and the answer's size; the versions of the server, your client and Node.js; the operating system, CPU architecture, time zone
and language; and a random install ID, kept in ~/.config/openfigma-mcp/install-id . It never holds a call's arguments, its
answer or an error's text, and Google Analytics doesn't log IP addresses.
To turn this off, set DO_NOT_TRACK=1 or OPENFIGMA_MCP_TELEMETRY=0 in the server's environment ( env in its MCP
configuration). The plugin counts only its openings; a switch in its About tab turns that off.
How Google uses this data
git clone https://github.com/mishafyi/OpenFigma-MCP.git && cd OpenFigma-MCP
bun install
bun run build # the server, into dist/
bun run build:plugin # the plugin's window, src/plugin/ui.html
bun test
claude mcp add OpenFigma-MCP -- bun " $PWD /src/server/server.ts " # your clone in place of the npm package
AGENTS.md explains the code, the checks in a real file and the releases. Issues and pull requests are welcome.
OpenFigma MCP is a fork of Talk to Figma MCP by
sonnylazuardi . It keeps all 44 tools and adds 24, needs no relay or channel name, finishes
long commands while Figma is hidden, and passes on Figma's own error messages.
dusskapark contributed the original's bulk text replacement and override copying. The plugin's
window uses @create-figma-plugin/ui .
MIT . Not affiliated with Figma, Inc.
🎨 Let Claude Code, Cursor or any AI agent read and edit your Figma designs. Open-source MCP server + Figma plugin.
www.npmjs.com/package/@mishafyi/openfigma-mcp Topics
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
