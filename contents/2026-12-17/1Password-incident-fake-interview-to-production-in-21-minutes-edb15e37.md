---
source: "https://1password.com/blog/security-incident-technical-analysis-nov-2026"
hn_url: "https://news.ycombinator.com/item?id=50939388"
title: "1Password incident fake interview to production in 21 minutes"
article_title: "November 2026 Security Incident: Root Cause - Full report | 1Password"
image: "https://images.ctfassets.net/3091ajzcmzlr/3yu0DTU3edoU7HK8MxkW54/c5e7801fb8c0d7d52295da96af7e8013/business_2x.webp"
author: "wondersky"
captured_at: "2026-12-17T17:42:29Z"
capture_tool: "hn-digest"
hn_id: 50939388
score: 1
comments: 0
posted_at: "2026-12-17T17:40:40Z"
tags:
  - hacker-news
---

# 1Password incident fake interview to production in 21 minutes

- HN: [50939388](https://news.ycombinator.com/item?id=50939388)
- Source: [1password.com](https://1password.com/blog/security-incident-technical-analysis-nov-2026)
- Score: 1
- Comments: 0
- Posted: 2026-12-17T17:40:40Z

## Translation

Title: 1Password incident fake interview to production in 21 minutes
Article title: November 2026 Security Incident: Root Cause - Full report | 1Password
Description: Read a detailed report of 1Password’s November 2026 security incident, including the root causes, what happened, and the security improvements we’ve made.

Article text:
November 2026 Security Incident: Root Cause - Full report | 1Password Skip to Main Content 1Password for Agents: Give AI Agents access, not your passwords. Learn more Sign in Sign in Get started free Business Business
Partners Managed Service Providers
Enterprise Password Manager MSP Edition
1Password is the Official Cybersecurity Partner of Oracle Red Bull Racing
2026 Gartner® Magic Quadrant™ for SaaS Management Platforms
Technical analysis of the November 2026 security incident
On November 25, 2026, we shared an update on a security incident involving 1Password’s backend systems.
In this post we’re sharing our technical analysis alongside the November 2026 Security Incident: Root Cause and Remediation following the completion of our investigation.
On November 17, a threat actor began using a stolen GitHub token to access and download 1Password source code and data. On November 19, they used the same token to push malicious code that our release process deployed to a backend service. The threat actor used the compromised backend service to download certain data. Your vault data, the items in them, and the keys that protect them were not downloaded and are safe.
1Password took immediate action, disabling the compromised GitHub account, revoking the stolen token, and removing the access the threat actor had created, which prevented any further attempts to make unauthorized changes to our infrastructure and data. We have engaged Crowdstrike to validate our investigation and containment efforts, including the containment and remediation steps outlined in this report.
We’re sharing what we learned from our investigation so other security teams can learn from what happened and take proactive steps to reduce their own risk. This analysis answers four questions:
What information did the threat actor obtain?
Why did customer vault contents and the keys that protect them remain secure?
How did we break the attack chain, and what remediation have we completed?
The goal of this section is to describe the threat actor’s techniques and capabilities. Detection and response activities are included only where necessary for context.
Stage zero: Fraudulent interview
In early November 2026, a “recruiter” approached a 1Password developer on LinkedIn about a backend development role for a large European fintech company. The developer agreed to participate in the application process and a “live coding challenge." On November 14, they downloaded a repository onto their personal computer and completed the coding challenge. That download also included the threat actor’s malicious code.
While exploitation occurred on a personal device, our investigation indicates that the threat actor leveraged an established SSH connection to pivot to the developer’s 1Password Linux device which only had partial security tooling deployed.* This compromise enabled the threat actor to steal the developer’s 1Password GitHub CLI OAuth token for our internal GitHub organization.
*See ‘ How we’ve broken the attack chain ’ for more information
Stage one: Permission discovery & repository collection
Start: November 17, 20:35:39 UTC
Initial access with the stolen GitHub CLI OAuth token began on November 17. Appearing from 45[.]155[.]39[.]82, the threat actor used their own device and began investigating access:
GET /user
GET /user/orgs
GET /user/repos?affiliation=owner,collaborator,organization_member
User-Agent: credential-audit/1.0
With permissions gist , read:org , read:packages , repo , workflow , the threat actor paged through repositories:
GET /organizations/{org_id}/repos?type=private
GET /organizations/{org_id}/repos?type=all
User-Agent: repo-inventory/1.0
Then, the threat actor completed initial git clone operations, downloading their first repositories in less than nine minutes from initial access. After a cooldown period of about two days, the threat actor returned on November 19 to clone additional repositories.
Stage two: Testing credentials in files
Start: November 19, 04:23:14 UTC
The threat actor exploited a credential hard-coded in one of the stolen repositories.* The credential, an AWS service account access key, did not belong to the compromised developer. Logs demonstrated the threat actor tested the credential. This key held very limited permissions. The key could only list file names in one non-production bucket:
sts:GetCallerIdentity success
tagging:GetResources AccessDenied
s3:ListBuckets AccessDenied
lambda:ListFunctions AccessDenied
ec2:DescribeInstances UnauthorizedOperation
ec2:DescribeRegions UnauthorizedOperation
iam:GetUser AccessDenied
iam:ListAttachedUserPolicies AccessDenied
iam:ListUserPolicies AccessDenied
s3:ListObjects (one bucket) success
*See ‘ How we’ve broken the attack chain ’ for more information
Stage three: Targeting list creation & defense evasion
Start: November 19, 12:31:33 UTC
The threat actor returned to GitHub with a new user agent, repository-audit-readonly , and completed broad REST API requests.
GET /repositories/{id}/environments
GET /repositories/{id}/environments/{environment}/secrets
GET /repositories/{id}/environments/{environment}/variables
GET /repositories/{id}/actions/secrets
GET /repositories/{id}/actions/workflows
The threat actor then narrowed their focus to infrastructure repositories. Under the user agent dump-assessment , the threat actor listed each repository’s secret names and read their rulesets in detail.
GET /repositories/{id}/actions/secrets
GET /repositories/{id}/rulesets
GET /repositories/{id}/rulesets/{ruleset_id}
We concluded that the threat actor was building a target list: which repositories held deployment credentials, under what names, and which branches and tags were protected.
Reading rulesets first allowed the threat actor to avoid protected branches and tags, limiting failed attempts in logs. Combined with the tool-like user agent names, we assessed this activity as deliberate defense evasion.
Stage four: Secrets stealing via poisoned GitHub pipeline
Start: November, 19 13:40:28 UTC*
Within minutes of gathering the targeting list from Stage Three, the threat actor used three steps to steal the repository’s secrets:
The threat actor downloaded the existing workflow (e.g. deploy.yml ) to acquire the SHA of the workflow file being replaced. The workflow did not contain any hard-coded credentials, only secret names discovered in Stage Three.
GET /repositories/{id}/contents/.github/workflows/{existing}.yaml 200
The threat actor created a new branch, audit-<repo>-<number> , from the latest commit on main. Branch protection only covered main and release branches, so the new branch was unprotected.
On the new branch, the threat actor replaced the workflow with their own version. The new version encoded the workflow’s secrets and printed them to the job log.
POST /repositories/{id}/git/refs 201 new branch
PUT /repositories/{id}/contents/.github/workflows/{existing}.yaml 200 overwrite
The threat actor then triggered the workflow using two techniques:
Technique 1 (Manual run): Where the workflow could be started manually, the threat actor ran it from the new branch with an API call.
POST /repositories/{id}/actions/workflows/{existing}.yaml/dispatches 204
Technique 2 (Pull Request): Where the workflow only ran on pull requests, the threat actor opened a pull request from the new branch into main. Because the branch was in our own repository rather than a fork, GitHub treated it as trusted.
POST /repositories/{id}/pulls 201
In both cases, GitHub passed the workflow’s secrets to the job, and the threat actor’s code printed them in an encoded form. GitHub’s secret masking does not detect encoded secrets.
The threat actor polled the workflow’s run until the run completed and downloaded the log archive containing the encoded secrets.
GET /repositories/{id}/actions/workflows/{existing}.yaml/runs 200 (repeated)
GET /repositories/{id}/actions/runs/{run_id}/logs 302 (redirect to the log archive)
*Stages Four to Seven overlap. The threat actor began the production deployment (Stage Six) seconds after creating their first branch to steal secrets. The threat actor tested the stolen secrets (Stage Five) while the code was already running in production and exporting data (Stage Six and Seven).
Stage five: Stolen secrets acquired & leveraged
Start: November 19 13:40:50 UTC
The stolen secrets from Stage Four enabled the threat actor to test and expand access.
Bot account token: The threat actor tried a bot account's personal access token against several repositories. All repositories returned 404 , and the threat actor never tried the token again. Earlier in 2026 we disabled GitHub classic personal access token for this organization access in favor of fine‑grained access tokens.
Second AWS access key: The threat actor used this key two seconds after downloading the encoded secret from the workflow log (Stage Four). The threat actor ran the same checks as in Stage Two. The threat actor could assume one read-role, all other actions were denied.
sts:AssumeRole session name: read-only-inventory success
ec2:DescribeInstances UnauthorizedOperation
lambda:ListFunctions AccessDenied
The threat actor did not use the second AWS Key again.
Three GitHub App Private Keys: Exposed as a result of Stage Four (not used or tested until Stage Eight) the keys gave the threat actor write access to code and releases.
Stage six: Production code deployment
Start: November 19, 13:40:41 UTC
The threat actor targeted production directly in our internal GitHub organization. In a backend service’s repository, dubbed Repository 1, the threat actor pushed a tag that matched the release pattern, which our pipeline built into a container image and deployed to production:
Author: dump-bot <dump-bot[@]localhost>
Tag: release/2026.11.19.dump-git
Message: Add streaming offline dump
Misconfigured tag protection rules allowed the bypassing of our deployment and approval processes and let the threat actor's code reach production.* The commit added a database export and altered an existing API path to retrieve it. The commit also rewrote the service’s release workflow, stripping out steps not needed to deploy, such as tests.
The first release failed. The threat actor downloaded the failed job’s logs and 30 seconds later, pushed a fix that restored a supporting container the deployment needed. The next build was successfully deployed to production.
The threat actor continued pushing releases to optimize the export and fixed each failure. Overall, within 21 minutes the threat actor pushed code to this repository five times with three successful deployments.
The threat actor’s deployments were built to export data (Stage Seven). The code ran only on our servers. The deployments did not change any 1Password apps or browser extensions or modify customer data.
*See ‘ How we’ve broken the attack chain ’ for more information
Stage seven: Staging & exfiltration
Start: November 19, 13:46:50 UTC
The threat actor never connected to the database or the storage directly. The code ran inside the production service and used that service's own cloud role.
Deploy : The threat actor deployed their modified code to production (Stage Six).
Read : The modified code ran `SELECT *` on database tables, using the service’s own production database credentials.
Stage : It wrote the rows in chunks as files into the customer file-attachments bucket. Each file went under its own made-up account ID.
Serve : The code took over an existing route (GET /api/v2/template/default/{uuid}) and returned 24-hour TTL download links. The links were signed with the service’s own CDN signing key.
Request : The threat actor polled that route from 45[.]155[.]39[.]82 and received the signed links.
Download : The threat actor never accessed the bucket directly. Every file came through the CDN in front of it ( f.1passwordusercontent.com ). The threat actor downloaded staged files holding user records and file-reference rows.*
*See ‘ The Data Taken and

[truncated]

## Original Extract

Read a detailed report of 1Password’s November 2026 security incident, including the root causes, what happened, and the security improvements we’ve made.

November 2026 Security Incident: Root Cause - Full report | 1Password Skip to Main Content 1Password for Agents: Give AI Agents access, not your passwords. Learn more Sign in Sign in Get started free Business Business
Partners Managed Service Providers
Enterprise Password Manager MSP Edition
1Password is the Official Cybersecurity Partner of Oracle Red Bull Racing
2026 Gartner® Magic Quadrant™ for SaaS Management Platforms
Technical analysis of the November 2026 security incident
On November 25, 2026, we shared an update on a security incident involving 1Password’s backend systems.
In this post we’re sharing our technical analysis alongside the November 2026 Security Incident: Root Cause and Remediation following the completion of our investigation.
On November 17, a threat actor began using a stolen GitHub token to access and download 1Password source code and data. On November 19, they used the same token to push malicious code that our release process deployed to a backend service. The threat actor used the compromised backend service to download certain data. Your vault data, the items in them, and the keys that protect them were not downloaded and are safe.
1Password took immediate action, disabling the compromised GitHub account, revoking the stolen token, and removing the access the threat actor had created, which prevented any further attempts to make unauthorized changes to our infrastructure and data. We have engaged Crowdstrike to validate our investigation and containment efforts, including the containment and remediation steps outlined in this report.
We’re sharing what we learned from our investigation so other security teams can learn from what happened and take proactive steps to reduce their own risk. This analysis answers four questions:
What information did the threat actor obtain?
Why did customer vault contents and the keys that protect them remain secure?
How did we break the attack chain, and what remediation have we completed?
The goal of this section is to describe the threat actor’s techniques and capabilities. Detection and response activities are included only where necessary for context.
Stage zero: Fraudulent interview
In early November 2026, a “recruiter” approached a 1Password developer on LinkedIn about a backend development role for a large European fintech company. The developer agreed to participate in the application process and a “live coding challenge." On November 14, they downloaded a repository onto their personal computer and completed the coding challenge. That download also included the threat actor’s malicious code.
While exploitation occurred on a personal device, our investigation indicates that the threat actor leveraged an established SSH connection to pivot to the developer’s 1Password Linux device which only had partial security tooling deployed.* This compromise enabled the threat actor to steal the developer’s 1Password GitHub CLI OAuth token for our internal GitHub organization.
*See ‘ How we’ve broken the attack chain ’ for more information
Stage one: Permission discovery & repository collection
Start: November 17, 20:35:39 UTC
Initial access with the stolen GitHub CLI OAuth token began on November 17. Appearing from 45[.]155[.]39[.]82, the threat actor used their own device and began investigating access:
GET /user
GET /user/orgs
GET /user/repos?affiliation=owner,collaborator,organization_member
User-Agent: credential-audit/1.0
With permissions gist , read:org , read:packages , repo , workflow , the threat actor paged through repositories:
GET /organizations/{org_id}/repos?type=private
GET /organizations/{org_id}/repos?type=all
User-Agent: repo-inventory/1.0
Then, the threat actor completed initial git clone operations, downloading their first repositories in less than nine minutes from initial access. After a cooldown period of about two days, the threat actor returned on November 19 to clone additional repositories.
Stage two: Testing credentials in files
Start: November 19, 04:23:14 UTC
The threat actor exploited a credential hard-coded in one of the stolen repositories.* The credential, an AWS service account access key, did not belong to the compromised developer. Logs demonstrated the threat actor tested the credential. This key held very limited permissions. The key could only list file names in one non-production bucket:
sts:GetCallerIdentity success
tagging:GetResources AccessDenied
s3:ListBuckets AccessDenied
lambda:ListFunctions AccessDenied
ec2:DescribeInstances UnauthorizedOperation
ec2:DescribeRegions UnauthorizedOperation
iam:GetUser AccessDenied
iam:ListAttachedUserPolicies AccessDenied
iam:ListUserPolicies AccessDenied
s3:ListObjects (one bucket) success
*See ‘ How we’ve broken the attack chain ’ for more information
Stage three: Targeting list creation & defense evasion
Start: November 19, 12:31:33 UTC
The threat actor returned to GitHub with a new user agent, repository-audit-readonly , and completed broad REST API requests.
GET /repositories/{id}/environments
GET /repositories/{id}/environments/{environment}/secrets
GET /repositories/{id}/environments/{environment}/variables
GET /repositories/{id}/actions/secrets
GET /repositories/{id}/actions/workflows
The threat actor then narrowed their focus to infrastructure repositories. Under the user agent dump-assessment , the threat actor listed each repository’s secret names and read their rulesets in detail.
GET /repositories/{id}/actions/secrets
GET /repositories/{id}/rulesets
GET /repositories/{id}/rulesets/{ruleset_id}
We concluded that the threat actor was building a target list: which repositories held deployment credentials, under what names, and which branches and tags were protected.
Reading rulesets first allowed the threat actor to avoid protected branches and tags, limiting failed attempts in logs. Combined with the tool-like user agent names, we assessed this activity as deliberate defense evasion.
Stage four: Secrets stealing via poisoned GitHub pipeline
Start: November, 19 13:40:28 UTC*
Within minutes of gathering the targeting list from Stage Three, the threat actor used three steps to steal the repository’s secrets:
The threat actor downloaded the existing workflow (e.g. deploy.yml ) to acquire the SHA of the workflow file being replaced. The workflow did not contain any hard-coded credentials, only secret names discovered in Stage Three.
GET /repositories/{id}/contents/.github/workflows/{existing}.yaml 200
The threat actor created a new branch, audit-<repo>-<number> , from the latest commit on main. Branch protection only covered main and release branches, so the new branch was unprotected.
On the new branch, the threat actor replaced the workflow with their own version. The new version encoded the workflow’s secrets and printed them to the job log.
POST /repositories/{id}/git/refs 201 new branch
PUT /repositories/{id}/contents/.github/workflows/{existing}.yaml 200 overwrite
The threat actor then triggered the workflow using two techniques:
Technique 1 (Manual run): Where the workflow could be started manually, the threat actor ran it from the new branch with an API call.
POST /repositories/{id}/actions/workflows/{existing}.yaml/dispatches 204
Technique 2 (Pull Request): Where the workflow only ran on pull requests, the threat actor opened a pull request from the new branch into main. Because the branch was in our own repository rather than a fork, GitHub treated it as trusted.
POST /repositories/{id}/pulls 201
In both cases, GitHub passed the workflow’s secrets to the job, and the threat actor’s code printed them in an encoded form. GitHub’s secret masking does not detect encoded secrets.
The threat actor polled the workflow’s run until the run completed and downloaded the log archive containing the encoded secrets.
GET /repositories/{id}/actions/workflows/{existing}.yaml/runs 200 (repeated)
GET /repositories/{id}/actions/runs/{run_id}/logs 302 (redirect to the log archive)
*Stages Four to Seven overlap. The threat actor began the production deployment (Stage Six) seconds after creating their first branch to steal secrets. The threat actor tested the stolen secrets (Stage Five) while the code was already running in production and exporting data (Stage Six and Seven).
Stage five: Stolen secrets acquired & leveraged
Start: November 19 13:40:50 UTC
The stolen secrets from Stage Four enabled the threat actor to test and expand access.
Bot account token: The threat actor tried a bot account's personal access token against several repositories. All repositories returned 404 , and the threat actor never tried the token again. Earlier in 2026 we disabled GitHub classic personal access token for this organization access in favor of fine‑grained access tokens.
Second AWS access key: The threat actor used this key two seconds after downloading the encoded secret from the workflow log (Stage Four). The threat actor ran the same checks as in Stage Two. The threat actor could assume one read-role, all other actions were denied.
sts:AssumeRole session name: read-only-inventory success
ec2:DescribeInstances UnauthorizedOperation
lambda:ListFunctions AccessDenied
The threat actor did not use the second AWS Key again.
Three GitHub App Private Keys: Exposed as a result of Stage Four (not used or tested until Stage Eight) the keys gave the threat actor write access to code and releases.
Stage six: Production code deployment
Start: November 19, 13:40:41 UTC
The threat actor targeted production directly in our internal GitHub organization. In a backend service’s repository, dubbed Repository 1, the threat actor pushed a tag that matched the release pattern, which our pipeline built into a container image and deployed to production:
Author: dump-bot <dump-bot[@]localhost>
Tag: release/2026.11.19.dump-git
Message: Add streaming offline dump
Misconfigured tag protection rules allowed the bypassing of our deployment and approval processes and let the threat actor's code reach production.* The commit added a database export and altered an existing API path to retrieve it. The commit also rewrote the service’s release workflow, stripping out steps not needed to deploy, such as tests.
The first release failed. The threat actor downloaded the failed job’s logs and 30 seconds later, pushed a fix that restored a supporting container the deployment needed. The next build was successfully deployed to production.
The threat actor continued pushing releases to optimize the export and fixed each failure. Overall, within 21 minutes the threat actor pushed code to this repository five times with three successful deployments.
The threat actor’s deployments were built to export data (Stage Seven). The code ran only on our servers. The deployments did not change any 1Password apps or browser extensions or modify customer data.
*See ‘ How we’ve broken the attack chain ’ for more information
Stage seven: Staging & exfiltration
Start: November 19, 13:46:50 UTC
The threat actor never connected to the database or the storage directly. The code ran inside the production service and used that service's own cloud role.
Deploy : The threat actor deployed their modified code to production (Stage Six).
Read : The modified code ran `SELECT *` on database tables, using the service’s own production database credentials.
Stage : It wrote the rows in chunks as files into the customer file-attachments bucket. Each file went under its own made-up account ID.
Serve : The code took over an existing route (GET /api/v2/template/default/{uuid}) and returned 24-hour TTL download links. The links were signed with the service’s own CDN signing key.
Request : The threat actor polled that route from 45[.]155[.]39[.]82 and received the signed links.
Download : The threat actor never accessed the bucket directly. Every file came through the CDN in front of it ( f.1passwordusercontent.com ). The threat actor downloaded staged files holding user records and file-reference rows.*
*See ‘ The Data Taken and

[truncated]
