---
source: "https://github.com/Scalerize/InfiniteGpu"
hn_url: "https://news.ycombinator.com/item?id=51021560"
title: "Show HN: InfiniteGPU – Open-source AI compute network running HuggingFace models"
article_title: "GitHub - Scalerize/InfiniteGpu: 💻InfiniteGPU is a platform that enables effortless exchange of compute resources for AI workloads · GitHub"
image: "https://opengraph.githubassets.com/8ee67596b61ea4b7bf60c4a5fb423efe53fff90ea3a82d047a057d25154454c2/Scalerize/InfiniteGpu"
author: "frank_lbt"
captured_at: "2026-12-23T12:08:10Z"
capture_tool: "hn-digest"
hn_id: 51021560
score: 2
comments: 0
posted_at: "2026-12-23T11:31:35Z"
tags:
  - hacker-news
---

# Show HN: InfiniteGPU – Open-source AI compute network running HuggingFace models

- HN: [51021560](https://news.ycombinator.com/item?id=51021560)
- Source: [github.com](https://github.com/Scalerize/InfiniteGpu)
- Score: 2
- Comments: 0
- Posted: 2026-12-23T11:31:35Z

## Translation

Title: Show HN: InfiniteGPU – Open-source AI compute network running HuggingFace models
Article title: GitHub - Scalerize/InfiniteGpu: 💻InfiniteGPU is a platform that enables effortless exchange of compute resources for AI workloads · GitHub
Description: 💻InfiniteGPU is a platform that enables effortless exchange of compute resources for AI workloads - Scalerize/InfiniteGpu

Article text:
GitHub - Scalerize/InfiniteGpu: 💻InfiniteGPU is a platform that enables effortless exchange of compute resources for AI workloads · GitHub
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
Scalerize
InfiniteGpu Public Notifications You must be signed in to change notification settings
Star 82 ( 82 ) You must be signed in to star a repository
💻InfiniteGPU is a platform that enables effortless exchange of compute resources for AI workloads
infinite-gpu.scalerize.fr Resources
Readme MIT license Activity Custom properties Stars
5 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
152 Commits 152 Commits Folders and files
backend backend compute compute desktop desktop frontend frontend landing landing shared/ InfiniteGPU.Contracts shared/ InfiniteGPU.Contracts tests tests tools/ inference-lab tools/ inference-lab .env.example .env.example .gitignore .gitignore AGENTS.md AGENTS.md InfiniteGPU.Server.slnf InfiniteGPU.Server.slnf InfiniteGPU.sln InfiniteGPU.sln LICENSE LICENSE README.md README.md dev.ps1 dev.ps1 update-version.ps1 update-version.ps1 View all files Repository files navigation
InfiniteGPU runs inference and training on Windows computers that opt in to share resources. Requesters submit work from the desktop app or API. Providers choose whether to share a device and whether to allow direct connections. A .NET service schedules work, tracks progress and settles completed tasks in USD.
Download for Windows · API guide · Windows packaging
In API access → API keys , create a key with Templates and direct inference permissions. Save the secret when it appears. Install the Python openai package and set INFINITEGPU_API_KEY in a server-side environment. This example submits real work to the marketplace and requires a funded account. The local test options below use disposable accounts.
import os
from openai import OpenAI
client = OpenAI (
api_key = os . environ [ "INFINITEGPU_API_KEY" ],
base_url = "https://api.infinite-gpu.scalerize.fr/v1" ,
)
result = client . completions . create (
model = "HuggingFaceTB/SmolLM2-135M" ,
prompt = "Water freezes at zero degrees" ,
temperature = 0 ,
max_tokens = 1 ,
extra_body = { "worker_count" : 3 },
)
print ( result . choices [ 0 ]. text ) # " Celsius"
Omit worker_count to let the scheduler choose. Each accepted generation creates one task, including a batch. To retry the same operation, use the same Idempotency-Key and request body. Streams and ordinary JSON responses report the same task and token usage. A model terminator ends the sequence and counts toward usage without appearing in the returned text. Stop strings, token limits and context limits can end a sequence earlier.
The compatible endpoints are GET /v1/models , POST /v1/completions and POST /v1/chat/completions , with status and cancellation routes for long jobs.
Reuse a Hugging Face or ONNX model
Choose a supported model in Requests to run it once, or publish a template in API access and assign it to a key. For example, a captioning template can take a different batch of product photos on every call. Use Assigned templates permissions to limit a key to its published templates.
Read the input and output definitions with GET /v1/templates/{id} .
Request a price with POST /v1/templates/{id}/quotes . Send the quoted inputs and quote ID to POST /v1/templates/{id}/runs .
Follow the task with GET /v1/runs/{taskId} . Append /topology for the worker graph or /receipt for the final charge.
The previous ONNX /api/inference routes have been retired. Existing definitions were migrated to templates. The API guide includes cURL, Python and .NET examples for templates, direct runs and file uploads.
Workload
How the work is divided
Execution and recovery
Hugging Face pipelines
Independent examples can run on different PCs. The selected task determines the inputs and outputs, including text, images and audio.
The client checks the pinned model revision, supported formats and worker capacity. A model must fit on a single eligible PC for this execution path.
Native language inference
Contiguous decoder layers on devices with enough RAM and cache space. The planner considers cached layers, bandwidth, latency and available workers.
Providers fetch assigned ranges of pinned public Safetensors files. Each stage keeps its own attention cache. Windows workers can offload suitable matrix operations to a DirectX GPU.
Language training
LoRA updates on the query and value projections of supported dense models. The frozen base stays in place.
Forward activations and reverse gradients cross stage boundaries. A complete versioned checkpoint can resume with a different number of workers.
ONNX inference
Compatible graphs can be split into stages and batches. Input names, shapes, batch axes and output ordering are validated.
ONNX Runtime uses CPU, DirectML or compatible Windows ML hardware where supported. The Windows worker runs in an AppContainer.
ONNX training
Training artifacts, input samples and labels are assigned to workers. Synchronous rounds wait for the required participants.
The coordinator validates the results before a reduced checkpoint advances the round.
The native language engine supports selected dense Llama and Qwen2 architectures. Model context, available devices and memory limit each plan. Default service limits include 24 stages, 32,768 context tokens and 4,096 generated tokens per call. A single stage, including its working memory, must fit on an eligible device. More devices can make a larger model feasible. Network latency can make a single short response slower.
The API coordinates real-time sessions on one instance. SignalR delivers assignments. Direct WebRTC links can carry intermediate tensors when participants opt in. A bounded relay handles eligible fallback traffic. The service records task state in SQL Server and stores task files in Azure Blob Storage. Keep the API on one instance until connection routing, admission and in-memory session state are shared.
Data handling. Use inputs and models that you may share with other computers. Providers can see their inputs, activations or gradients. The API records requests and results. Peers on direct connections can see each other's network addresses. ONNX workers use network-isolated AppContainers, while the separate language worker needs network and model-cache access and runs with a Windows Job memory ceiling. Reviewed model formats and process isolation do not make an untrusted provider a confidential computing environment.
Use .NET 10, SQL Server LocalDB, PowerShell 7.4 or newer and Node.js 22.12 or newer on Windows x64. For the desktop build, install WinUI tooling, the Windows SDK, WebView2 and the x64 Visual C++ runtime. A .NET build of the API alone does not require the desktop toolchain.
In a clean PowerShell session, use a dedicated local database. The example creates a new catalog and a temporary JWT key. Start the Azurite Blob service for local storage operations. Leave Stripe and Mailgun unconfigured for local API checks. Use the isolated test hosts for external integrations.
$ env: ASPNETCORE_ENVIRONMENT = ' Development '
$ env: ConnectionStrings__DefaultConnection = ' Server=(localdb)\MSSQLLocalDB;Database=InfiniteGPU_Dev;Integrated Security=true;TrustServerCertificate=true '
$ env: Database__ApplyMigrationsOnStartup = ' true '
$ env: Jwt__Key = [ Convert ]::ToBase64String([ Security.Cryptography.RandomNumberGenerator ]::GetBytes( 48 ))
$ env: Jwt__AcceptLegacySessions = ' false '
$ env: AzureStorage__ConnectionString = ' UseDevelopmentStorage=true '
dotnet run -- project backend / InfiniteGPU.Backend -- launch - profile http
Check http://localhost:5116/health/live for HTTP 200 and /health/ready for HTTP 204. The second probe checks access to the expected SQL schema. Reuse the local JWT key between runs if sessions must survive restarts. Only development mode with INFINITEGPU_LOAD_LOCAL_ENV=1 loads a backend .env from its working directory. Host environment variables take precedence.
Open InfiniteGPU.sln for all .NET projects, the frontend sources and the landing page. Use the x64 configuration for development on Windows. The server filter loads the API, shared libraries and server checks without the Windows toolchain.
Start the React frontend in a second terminal and launch the x64 Debug target in the main solution or InfiniteGPU.Desktop.slnx . The WebView2 shell supplies the bridge for sign-in, device monitoring, file pickers and sharing. Model execution uses the worker binaries packaged alongside the shell.
Run from the repository root. The integration suites use disposable SQL Server LocalDB catalogs. Stripe and mail delivery use test doubles in these suites.
dotnet build InfiniteGPU.Server.slnf - c Release
# Full Windows solution, including desktop and test programs
dotnet build InfiniteGPU.sln - c Release - p:Platform = x64
dotnet test tests / InfiniteGPU.HubTests - c Release
dotnet run -- project tests / InfiniteGPU.Validation - c Release
dotnet run -- project tests / InfiniteGPU.DispatchTests - c Release
dotnet run -- project tests / InfiniteGPU.DispatchTests - c Release -- -- stripe - mode
dotnet run -- project tests / InfiniteGPU.ExecutionTests - c Release
dotnet run -- project tests / InfiniteGPU.ExecutionTests - c Release -- -- completions
dotnet run -- project tests / InfiniteGPU.TrainingTests / Coordination - c Release
dotnet run -- project tests / InfiniteGPU.MigrationTests - c Release
For a real three-process language run, see the cluster tests . Their model download is opt-in. The browser checks run against fixtures. The database guide lists the compiled queries and their expected access paths.
MIT license . Third-party software and model weights retain their own license terms.
💻InfiniteGPU is a platform that enables effortless exchange of compute resources for AI workloads
infinite-gpu.scalerize.fr Resources
Readme MIT license Activity Custom properties Stars
5 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

💻InfiniteGPU is a platform that enables effortless exchange of compute resources for AI workloads - Scalerize/InfiniteGpu

GitHub - Scalerize/InfiniteGpu: 💻InfiniteGPU is a platform that enables effortless exchange of compute resources for AI workloads · GitHub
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
Scalerize
InfiniteGpu Public Notifications You must be signed in to change notification settings
Star 82 ( 82 ) You must be signed in to star a repository
💻InfiniteGPU is a platform that enables effortless exchange of compute resources for AI workloads
infinite-gpu.scalerize.fr Resources
Readme MIT license Activity Custom properties Stars
5 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
152 Commits 152 Commits Folders and files
backend backend compute compute desktop desktop frontend frontend landing landing shared/ InfiniteGPU.Contracts shared/ InfiniteGPU.Contracts tests tests tools/ inference-lab tools/ inference-lab .env.example .env.example .gitignore .gitignore AGENTS.md AGENTS.md InfiniteGPU.Server.slnf InfiniteGPU.Server.slnf InfiniteGPU.sln InfiniteGPU.sln LICENSE LICENSE README.md README.md dev.ps1 dev.ps1 update-version.ps1 update-version.ps1 View all files Repository files navigation
InfiniteGPU runs inference and training on Windows computers that opt in to share resources. Requesters submit work from the desktop app or API. Providers choose whether to share a device and whether to allow direct connections. A .NET service schedules work, tracks progress and settles completed tasks in USD.
Download for Windows · API guide · Windows packaging
In API access → API keys , create a key with Templates and direct inference permissions. Save the secret when it appears. Install the Python openai package and set INFINITEGPU_API_KEY in a server-side environment. This example submits real work to the marketplace and requires a funded account. The local test options below use disposable accounts.
import os
from openai import OpenAI
client = OpenAI (
api_key = os . environ [ "INFINITEGPU_API_KEY" ],
base_url = "https://api.infinite-gpu.scalerize.fr/v1" ,
)
result = client . completions . create (
model = "HuggingFaceTB/SmolLM2-135M" ,
prompt = "Water freezes at zero degrees" ,
temperature = 0 ,
max_tokens = 1 ,
extra_body = { "worker_count" : 3 },
)
print ( result . choices [ 0 ]. text ) # " Celsius"
Omit worker_count to let the scheduler choose. Each accepted generation creates one task, including a batch. To retry the same operation, use the same Idempotency-Key and request body. Streams and ordinary JSON responses report the same task and token usage. A model terminator ends the sequence and counts toward usage without appearing in the returned text. Stop strings, token limits and context limits can end a sequence earlier.
The compatible endpoints are GET /v1/models , POST /v1/completions and POST /v1/chat/completions , with status and cancellation routes for long jobs.
Reuse a Hugging Face or ONNX model
Choose a supported model in Requests to run it once, or publish a template in API access and assign it to a key. For example, a captioning template can take a different batch of product photos on every call. Use Assigned templates permissions to limit a key to its published templates.
Read the input and output definitions with GET /v1/templates/{id} .
Request a price with POST /v1/templates/{id}/quotes . Send the quoted inputs and quote ID to POST /v1/templates/{id}/runs .
Follow the task with GET /v1/runs/{taskId} . Append /topology for the worker graph or /receipt for the final charge.
The previous ONNX /api/inference routes have been retired. Existing definitions were migrated to templates. The API guide includes cURL, Python and .NET examples for templates, direct runs and file uploads.
Workload
How the work is divided
Execution and recovery
Hugging Face pipelines
Independent examples can run on different PCs. The selected task determines the inputs and outputs, including text, images and audio.
The client checks the pinned model revision, supported formats and worker capacity. A model must fit on a single eligible PC for this execution path.
Native language inference
Contiguous decoder layers on devices with enough RAM and cache space. The planner considers cached layers, bandwidth, latency and available workers.
Providers fetch assigned ranges of pinned public Safetensors files. Each stage keeps its own attention cache. Windows workers can offload suitable matrix operations to a DirectX GPU.
Language training
LoRA updates on the query and value projections of supported dense models. The frozen base stays in place.
Forward activations and reverse gradients cross stage boundaries. A complete versioned checkpoint can resume with a different number of workers.
ONNX inference
Compatible graphs can be split into stages and batches. Input names, shapes, batch axes and output ordering are validated.
ONNX Runtime uses CPU, DirectML or compatible Windows ML hardware where supported. The Windows worker runs in an AppContainer.
ONNX training
Training artifacts, input samples and labels are assigned to workers. Synchronous rounds wait for the required participants.
The coordinator validates the results before a reduced checkpoint advances the round.
The native language engine supports selected dense Llama and Qwen2 architectures. Model context, available devices and memory limit each plan. Default service limits include 24 stages, 32,768 context tokens and 4,096 generated tokens per call. A single stage, including its working memory, must fit on an eligible device. More devices can make a larger model feasible. Network latency can make a single short response slower.
The API coordinates real-time sessions on one instance. SignalR delivers assignments. Direct WebRTC links can carry intermediate tensors when participants opt in. A bounded relay handles eligible fallback traffic. The service records task state in SQL Server and stores task files in Azure Blob Storage. Keep the API on one instance until connection routing, admission and in-memory session state are shared.
Data handling. Use inputs and models that you may share with other computers. Providers can see their inputs, activations or gradients. The API records requests and results. Peers on direct connections can see each other's network addresses. ONNX workers use network-isolated AppContainers, while the separate language worker needs network and model-cache access and runs with a Windows Job memory ceiling. Reviewed model formats and process isolation do not make an untrusted provider a confidential computing environment.
Use .NET 10, SQL Server LocalDB, PowerShell 7.4 or newer and Node.js 22.12 or newer on Windows x64. For the desktop build, install WinUI tooling, the Windows SDK, WebView2 and the x64 Visual C++ runtime. A .NET build of the API alone does not require the desktop toolchain.
In a clean PowerShell session, use a dedicated local database. The example creates a new catalog and a temporary JWT key. Start the Azurite Blob service for local storage operations. Leave Stripe and Mailgun unconfigured for local API checks. Use the isolated test hosts for external integrations.
$ env: ASPNETCORE_ENVIRONMENT = ' Development '
$ env: ConnectionStrings__DefaultConnection = ' Server=(localdb)\MSSQLLocalDB;Database=InfiniteGPU_Dev;Integrated Security=true;TrustServerCertificate=true '
$ env: Database__ApplyMigrationsOnStartup = ' true '
$ env: Jwt__Key = [ Convert ]::ToBase64String([ Security.Cryptography.RandomNumberGenerator ]::GetBytes( 48 ))
$ env: Jwt__AcceptLegacySessions = ' false '
$ env: AzureStorage__ConnectionString = ' UseDevelopmentStorage=true '
dotnet run -- project backend / InfiniteGPU.Backend -- launch - profile http
Check http://localhost:5116/health/live for HTTP 200 and /health/ready for HTTP 204. The second probe checks access to the expected SQL schema. Reuse the local JWT key between runs if sessions must survive restarts. Only development mode with INFINITEGPU_LOAD_LOCAL_ENV=1 loads a backend .env from its working directory. Host environment variables take precedence.
Open InfiniteGPU.sln for all .NET projects, the frontend sources and the landing page. Use the x64 configuration for development on Windows. The server filter loads the API, shared libraries and server checks without the Windows toolchain.
Start the React frontend in a second terminal and launch the x64 Debug target in the main solution or InfiniteGPU.Desktop.slnx . The WebView2 shell supplies the bridge for sign-in, device monitoring, file pickers and sharing. Model execution uses the worker binaries packaged alongside the shell.
Run from the repository root. The integration suites use disposable SQL Server LocalDB catalogs. Stripe and mail delivery use test doubles in these suites.
dotnet build InfiniteGPU.Server.slnf - c Release
# Full Windows solution, including desktop and test programs
dotnet build InfiniteGPU.sln - c Release - p:Platform = x64
dotnet test tests / InfiniteGPU.HubTests - c Release
dotnet run -- project tests / InfiniteGPU.Validation - c Release
dotnet run -- project tests / InfiniteGPU.DispatchTests - c Release
dotnet run -- project tests / InfiniteGPU.DispatchTests - c Release -- -- stripe - mode
dotnet run -- project tests / InfiniteGPU.ExecutionTests - c Release
dotnet run -- project tests / InfiniteGPU.ExecutionTests - c Release -- -- completions
dotnet run -- project tests / InfiniteGPU.TrainingTests / Coordination - c Release
dotnet run -- project tests / InfiniteGPU.MigrationTests - c Release
For a real three-process language run, see the cluster tests . Their model download is opt-in. The browser checks run against fixtures. The database guide lists the compiled queries and their expected access paths.
MIT license . Third-party software and model weights retain their own license terms.
💻InfiniteGPU is a platform that enables effortless exchange of compute resources for AI workloads
infinite-gpu.scalerize.fr Resources
Readme MIT license Activity Custom properties Stars
5 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
