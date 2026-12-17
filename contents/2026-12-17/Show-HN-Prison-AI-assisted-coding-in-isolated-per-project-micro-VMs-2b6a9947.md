---
source: "https://github.com/gjazali/prison"
hn_url: "https://news.ycombinator.com/item?id=50938491"
title: "Show HN: Prison – AI-assisted coding in isolated per-project micro-VMs"
article_title: "GitHub - gjazali/prison: Run AI agents in isolated per-project micro-VMs easily · GitHub"
image: "https://opengraph.githubassets.com/3102bd254de4a2827bd91af4595bde7c642393070274516bbce59ec0567b0b98/gjazali/prison"
author: "jazali"
captured_at: "2026-12-17T17:43:06Z"
capture_tool: "hn-digest"
hn_id: 50938491
score: 2
comments: 0
posted_at: "2026-12-17T16:42:46Z"
tags:
  - hacker-news
---

# Show HN: Prison – AI-assisted coding in isolated per-project micro-VMs

- HN: [50938491](https://news.ycombinator.com/item?id=50938491)
- Source: [github.com](https://github.com/gjazali/prison)
- Score: 2
- Comments: 0
- Posted: 2026-12-17T16:42:46Z

## Translation

Title: Show HN: Prison – AI-assisted coding in isolated per-project micro-VMs
Article title: GitHub - gjazali/prison: Run AI agents in isolated per-project micro-VMs easily · GitHub
Description: Run AI agents in isolated per-project micro-VMs easily - gjazali/prison

Article text:
GitHub - gjazali/prison: Run AI agents in isolated per-project micro-VMs easily · GitHub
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
gjazali
prison Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Run AI agents in isolated per-project micro-VMs easily
Readme Apache-2.0 license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
61 Commits 61 Commits Folders and files
.github/ workflows .github/ workflows cmd cmd docs docs e2e e2e images images internal internal kernel kernel packaging packaging plugins/ inmates plugins/ inmates .gitignore .gitignore .golangci.yml .golangci.yml AGENTS.md AGENTS.md LICENSE LICENSE Makefile Makefile README.md README.md embed.go embed.go embed_kernel.go embed_kernel.go embed_other.go embed_other.go embed_test.go embed_test.go go.mod go.mod go.sum go.sum View all files Repository files navigation
Note: Documentation on the architecture, and on Inmate writing, is in
progress and will be published soon.
Easily run interactive sessions with any tools inside per-project micro-VMs, in
isolation from your machine.
There are plenty of use cases for Prison. The most notable one today (and the
original reason for Prison's development) is running AI-assisted interactive
coding tools without them having access to your entire computer's file system.
Prison makes doing that easier by automating all the work for micro-VM
maintenance, coding session management, file mounts, egress rules and
supervision, and even credentials handling.
A dedicated secrets manager in Prison protects your credentials, like your
signing keys and API keys, from the processes you chose to isolate inside it.
This way, your AI agents will be able to use them even though they can't read
their value directly.
This is done through a proxy system in Prison's networking architecture. See
docs/ARCHITECTURE.md
for more information on the architecture that enable the security of Prison.
Prison also has an ecosystem detector, which helps with installing the required
packages, executing setup commands, as well as determining the paths to ignore.
See Prison Ecosystems for more details.
When first-class integration is written for a specific tool to run in Prison,
that tool can be referred to as an Inmate (Claude Code is an example of an
inmate that is shipped with Prison). Prison uses Apple's
Virtualization.framework
on macOS and Amazon's Firecracker on
Linux as the micro-VM back-end.
Inmates use a plugin system, so anyone can write their own and users can install
them easily.
The following Inmates are bundled with Prison:
Claude Code: prison claude-code (alias: prison claude )
Antigravity: prison antigravity-cli (alias: prison agy )
Cursor: prison cursor-cli (aliases: prison cursor-agent , prison agent )
GitHub Copilot: prison copilot-cli (alias: prison copilot )
Kiro: prison kiro-cli (alias: prison kiro )
How Is Prison Different From Docker Sandboxes?
I started developing the proof-of-concept for Prison around August 2026 (with a
couple dozen Shell scripts stitched together). And back then, I was not aware
of Docker Sandboxes (which was released earlier), so Prison was developed
independently of it. The advantages of Prison, as of December 2026, roughly
boils down to these:
Prison is fully open source under the
Apache 2.0 license ;
it runs entirely locally without sign-ins and telemetry;
it's generally tighter on security defaults (e.g., sudo disabled by
default, .git/hooks and .git/config are mounted read-only, etc.);
it has better portability for the local config, prison.toml (Prison's
equivalent of sbxenv.yaml ), as it is designed to live right inside the
mounted project repository (Docker recommends keeping sbxenv.yaml containing
hooks outside of writable mounted workspaces);
it has a more granular secrets manager controls (security wise, it also
issues per-host CAs restricted by critical X.509 nameConstraints over using
just a single broad MITM root CA);
clients inside Prison boxes work directly without proxy configuration (in
other words, no proxy-awareness is needed); and
it includes safety nets against destructive edits, history rewrites, and git gc in the form of checkpoints.
Installing Prison and Its Dependencies
You can install Prison with Homebrew (macOS on Apple Silicon and Linux on
x86_64 or arm64 ):
brew install gjazali/tap/prison
On Debian-based Linux distributions ( amd64 and arm64 ), you can also install
Prison via APT:
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://apt.jazali.net/archive-keyring.gpg | sudo tee /etc/apt/keyrings/jazali.gpg > /dev/null
sudo tee /etc/apt/sources.list.d/jazali.sources > /dev/null << ' EOF '
Types: deb
URIs: https://apt.jazali.net
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/jazali.gpg
EOF
sudo apt-get update
sudo apt-get install -y prison
Or build it from source by cloning this repository:
git clone https://github.com/gjazali/prison.git ~/prison
cd ~/prison
make
sudo make install
macOS Dependencies
On Apple Silicon macOS, Prison uses the built-in Virtualization.framework
through its companion prison-vz helper ( virtiofs for directory mounts and
virtio-vsock for broker and port forwarding). Building from source on macOS
requires Xcode Command Line Tools for swiftc and codesign .
Run make kernel before make to compile and embed the arm64 guest Linux
kernel locally via Docker or Apple Container. ( Release
builds already embed the kernel.)
On the first prison up or prison build , Prison unpacks the kernel and
assembles its on-demand BuildKit builder initramfs under
~/.prison/isolator/assets/ .
On Linux, for Prison to work, the host machine will need:
A CPU with KVM and access to /dev/kvm through the kvm group.
A running BuildKit daemon. (Prison will
find the rootless socket, the system socket, or the address in
BUILDKIT_HOST .)
nfs-kernel-server and nftables with systemd .
On Linux, make also builds the guest kernel, which may take a few minutes.
Configuring a Project for Prison
A per-project configuration file by the name of prison.toml can be defined
to control Prison's behavior for that project specifically:
[ prison ]
inmates = [ " claude-code " ] # The inmates that are installed in the Prison box
[ box ]
sudo = true # Whether or not root access inside the box will be allowed (default: false); this is required in order to use `sudo` in `[setup] commands` or `apt install` inside the box
ports = [ 8888 , 4321 ] # A list of ports to publish
shadow = [ " .venv " ] # Files and folder that will be kept out of the Prison box's worktree
[ setup ]
# These commands will run in the box right after it's created
commands = [
" sudo apt-get update " ,
" sudo apt-get -y install python3.11 " ,
" sudo apt-get -y install python3.11-venv " ,
" python3.11 -m venv .venv " ,
]
[ checkpoint ]
# These files will be ignored by Prison's checkpoints
ignore = [
" *.log " ,
" data/ "
]
[ egress ]
# Processes inside Prison are allowed to access these hostnames
hosts = [
" api.example.com " , # on port 80 and 443
" example.org:8081 " , # on port 8081
" example.net:* " , # on every port
]
[ secrets ]
# These define the credentials in the secrets manager that is needed by the box
require = [
" umls-api-key " # The name is defined through `prison secret`
]
[ environment ]
PYTHON_VERSION = " 3.11 " # The environment variables the box will start with
Prison will run with its default behavior without this file. Every time this
file is updated, you will have to approve the edits by running:
prison trust
It's designed this way because the prison.toml is also mounted to the isolated
box, which means processes inside the box can change it. Prison will ignore
everything in prison.toml unless it's been trusted, even if the change is
just one value in one table.
Also note that every time you add to the [prison] inmates table, you'll need
to re-run prison up to update the list of inmates actually present in the box.
This is because the box image is determined by this set of enabled inmates.
To create or update prison.toml interactively instead of writing it by hand,
run:
prison config init
If you have an ecosystem catalog installed, it will also detect your project's
ecosystems automatically. (This is discussed in the next subsection.)
Prison Ecosystems is a catalog
of definitions that detect your project's languages and tooling and propose
[box] shadow , [setup] commands , [checkpoint] ignore , and [egress] hosts
entries automatically.
Inside a project directory, fetch the ecosystem catalog and then initialize:
prison ecosystem update prison ecosystem init
(Or, just let prison config init pick up the initialization.)
You can also inspect available ecosystems with prison ecosystem list or point
prison ecosystem update at your own Git repository or local catalog directory.
To use Prison, enter the project directory you want Prison to isolate. And then,
run
prison up
to start the box. You can spawn a shell of the Prison box by using the command:
prison shell
To use an inmate inside the box, directly from the host
machine's terminal, run:
prison inmate_name
Find the valid Inmate names through:
prison inmate list
For each of these Inmates, you can get more details about them through:
prison inmate show inmate_name
If an Inmate requires authentication, initialize the secrets vault once and
store the Inmate's credential in it using prison inmate auth set :
prison secret init
prison inmate auth set claude-code --variable CLAUDE_CODE_OAUTH_TOKEN
prison up
prison claude
The snippet above sets the credentials for the claude-code Inmate (with
claude as its alias).
CLAUDE_CODE_OAUTH_TOKEN and ANTHROPIC_API_KEY are the credential names
listed by prison inmate show claude-code .
prison inmate auth set
Prison will prompt you for the credential value interactively.
For an Inmate that only accepts one credential (such as opencode ), you can
leave out --variable .
If you already have the key in a host environment variable, you can import it
with --from-environment :
prison inmate auth set claude-code --from-environment CLAUDE_CODE_OAUTH_TOKEN
When the host variable name matches one of the Inmate's accepted credentials,
--variable becomes optional. If the host variable has a different name,
then include both parameters:
prison inmate auth set claude-code --variable ANTHROPIC_API_KEY --from-environment WORK_ANTHROPIC_KEY
You can also pipe the credential on stdin .
The unsafe-command variant of claude-code
(claude --dangerously-skip-permissions) can be triggered through
prison claude --yolo .
You can list all the Prison boxes that are running through
prison list
and you can remove them by running
prison rm name
where name can be the full name listed by the BOX column

[truncated]

## Original Extract

Run AI agents in isolated per-project micro-VMs easily - gjazali/prison

GitHub - gjazali/prison: Run AI agents in isolated per-project micro-VMs easily · GitHub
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
gjazali
prison Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Run AI agents in isolated per-project micro-VMs easily
Readme Apache-2.0 license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
61 Commits 61 Commits Folders and files
.github/ workflows .github/ workflows cmd cmd docs docs e2e e2e images images internal internal kernel kernel packaging packaging plugins/ inmates plugins/ inmates .gitignore .gitignore .golangci.yml .golangci.yml AGENTS.md AGENTS.md LICENSE LICENSE Makefile Makefile README.md README.md embed.go embed.go embed_kernel.go embed_kernel.go embed_other.go embed_other.go embed_test.go embed_test.go go.mod go.mod go.sum go.sum View all files Repository files navigation
Note: Documentation on the architecture, and on Inmate writing, is in
progress and will be published soon.
Easily run interactive sessions with any tools inside per-project micro-VMs, in
isolation from your machine.
There are plenty of use cases for Prison. The most notable one today (and the
original reason for Prison's development) is running AI-assisted interactive
coding tools without them having access to your entire computer's file system.
Prison makes doing that easier by automating all the work for micro-VM
maintenance, coding session management, file mounts, egress rules and
supervision, and even credentials handling.
A dedicated secrets manager in Prison protects your credentials, like your
signing keys and API keys, from the processes you chose to isolate inside it.
This way, your AI agents will be able to use them even though they can't read
their value directly.
This is done through a proxy system in Prison's networking architecture. See
docs/ARCHITECTURE.md
for more information on the architecture that enable the security of Prison.
Prison also has an ecosystem detector, which helps with installing the required
packages, executing setup commands, as well as determining the paths to ignore.
See Prison Ecosystems for more details.
When first-class integration is written for a specific tool to run in Prison,
that tool can be referred to as an Inmate (Claude Code is an example of an
inmate that is shipped with Prison). Prison uses Apple's
Virtualization.framework
on macOS and Amazon's Firecracker on
Linux as the micro-VM back-end.
Inmates use a plugin system, so anyone can write their own and users can install
them easily.
The following Inmates are bundled with Prison:
Claude Code: prison claude-code (alias: prison claude )
Antigravity: prison antigravity-cli (alias: prison agy )
Cursor: prison cursor-cli (aliases: prison cursor-agent , prison agent )
GitHub Copilot: prison copilot-cli (alias: prison copilot )
Kiro: prison kiro-cli (alias: prison kiro )
How Is Prison Different From Docker Sandboxes?
I started developing the proof-of-concept for Prison around August 2026 (with a
couple dozen Shell scripts stitched together). And back then, I was not aware
of Docker Sandboxes (which was released earlier), so Prison was developed
independently of it. The advantages of Prison, as of December 2026, roughly
boils down to these:
Prison is fully open source under the
Apache 2.0 license ;
it runs entirely locally without sign-ins and telemetry;
it's generally tighter on security defaults (e.g., sudo disabled by
default, .git/hooks and .git/config are mounted read-only, etc.);
it has better portability for the local config, prison.toml (Prison's
equivalent of sbxenv.yaml ), as it is designed to live right inside the
mounted project repository (Docker recommends keeping sbxenv.yaml containing
hooks outside of writable mounted workspaces);
it has a more granular secrets manager controls (security wise, it also
issues per-host CAs restricted by critical X.509 nameConstraints over using
just a single broad MITM root CA);
clients inside Prison boxes work directly without proxy configuration (in
other words, no proxy-awareness is needed); and
it includes safety nets against destructive edits, history rewrites, and git gc in the form of checkpoints.
Installing Prison and Its Dependencies
You can install Prison with Homebrew (macOS on Apple Silicon and Linux on
x86_64 or arm64 ):
brew install gjazali/tap/prison
On Debian-based Linux distributions ( amd64 and arm64 ), you can also install
Prison via APT:
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://apt.jazali.net/archive-keyring.gpg | sudo tee /etc/apt/keyrings/jazali.gpg > /dev/null
sudo tee /etc/apt/sources.list.d/jazali.sources > /dev/null << ' EOF '
Types: deb
URIs: https://apt.jazali.net
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/jazali.gpg
EOF
sudo apt-get update
sudo apt-get install -y prison
Or build it from source by cloning this repository:
git clone https://github.com/gjazali/prison.git ~/prison
cd ~/prison
make
sudo make install
macOS Dependencies
On Apple Silicon macOS, Prison uses the built-in Virtualization.framework
through its companion prison-vz helper ( virtiofs for directory mounts and
virtio-vsock for broker and port forwarding). Building from source on macOS
requires Xcode Command Line Tools for swiftc and codesign .
Run make kernel before make to compile and embed the arm64 guest Linux
kernel locally via Docker or Apple Container. ( Release
builds already embed the kernel.)
On the first prison up or prison build , Prison unpacks the kernel and
assembles its on-demand BuildKit builder initramfs under
~/.prison/isolator/assets/ .
On Linux, for Prison to work, the host machine will need:
A CPU with KVM and access to /dev/kvm through the kvm group.
A running BuildKit daemon. (Prison will
find the rootless socket, the system socket, or the address in
BUILDKIT_HOST .)
nfs-kernel-server and nftables with systemd .
On Linux, make also builds the guest kernel, which may take a few minutes.
Configuring a Project for Prison
A per-project configuration file by the name of prison.toml can be defined
to control Prison's behavior for that project specifically:
[ prison ]
inmates = [ " claude-code " ] # The inmates that are installed in the Prison box
[ box ]
sudo = true # Whether or not root access inside the box will be allowed (default: false); this is required in order to use `sudo` in `[setup] commands` or `apt install` inside the box
ports = [ 8888 , 4321 ] # A list of ports to publish
shadow = [ " .venv " ] # Files and folder that will be kept out of the Prison box's worktree
[ setup ]
# These commands will run in the box right after it's created
commands = [
" sudo apt-get update " ,
" sudo apt-get -y install python3.11 " ,
" sudo apt-get -y install python3.11-venv " ,
" python3.11 -m venv .venv " ,
]
[ checkpoint ]
# These files will be ignored by Prison's checkpoints
ignore = [
" *.log " ,
" data/ "
]
[ egress ]
# Processes inside Prison are allowed to access these hostnames
hosts = [
" api.example.com " , # on port 80 and 443
" example.org:8081 " , # on port 8081
" example.net:* " , # on every port
]
[ secrets ]
# These define the credentials in the secrets manager that is needed by the box
require = [
" umls-api-key " # The name is defined through `prison secret`
]
[ environment ]
PYTHON_VERSION = " 3.11 " # The environment variables the box will start with
Prison will run with its default behavior without this file. Every time this
file is updated, you will have to approve the edits by running:
prison trust
It's designed this way because the prison.toml is also mounted to the isolated
box, which means processes inside the box can change it. Prison will ignore
everything in prison.toml unless it's been trusted, even if the change is
just one value in one table.
Also note that every time you add to the [prison] inmates table, you'll need
to re-run prison up to update the list of inmates actually present in the box.
This is because the box image is determined by this set of enabled inmates.
To create or update prison.toml interactively instead of writing it by hand,
run:
prison config init
If you have an ecosystem catalog installed, it will also detect your project's
ecosystems automatically. (This is discussed in the next subsection.)
Prison Ecosystems is a catalog
of definitions that detect your project's languages and tooling and propose
[box] shadow , [setup] commands , [checkpoint] ignore , and [egress] hosts
entries automatically.
Inside a project directory, fetch the ecosystem catalog and then initialize:
prison ecosystem update prison ecosystem init
(Or, just let prison config init pick up the initialization.)
You can also inspect available ecosystems with prison ecosystem list or point
prison ecosystem update at your own Git repository or local catalog directory.
To use Prison, enter the project directory you want Prison to isolate. And then,
run
prison up
to start the box. You can spawn a shell of the Prison box by using the command:
prison shell
To use an inmate inside the box, directly from the host
machine's terminal, run:
prison inmate_name
Find the valid Inmate names through:
prison inmate list
For each of these Inmates, you can get more details about them through:
prison inmate show inmate_name
If an Inmate requires authentication, initialize the secrets vault once and
store the Inmate's credential in it using prison inmate auth set :
prison secret init
prison inmate auth set claude-code --variable CLAUDE_CODE_OAUTH_TOKEN
prison up
prison claude
The snippet above sets the credentials for the claude-code Inmate (with
claude as its alias).
CLAUDE_CODE_OAUTH_TOKEN and ANTHROPIC_API_KEY are the credential names
listed by prison inmate show claude-code .
prison inmate auth set
Prison will prompt you for the credential value interactively.
For an Inmate that only accepts one credential (such as opencode ), you can
leave out --variable .
If you already have the key in a host environment variable, you can import it
with --from-environment :
prison inmate auth set claude-code --from-environment CLAUDE_CODE_OAUTH_TOKEN
When the host variable name matches one of the Inmate's accepted credentials,
--variable becomes optional. If the host variable has a different name,
then include both parameters:
prison inmate auth set claude-code --variable ANTHROPIC_API_KEY --from-environment WORK_ANTHROPIC_KEY
You can also pipe the credential on stdin .
The unsafe-command variant of claude-code
(claude --dangerously-skip-permissions) can be triggered through
prison claude --yolo .
You can list all the Prison boxes that are running through
prison list
and you can remove them by running
prison rm name
where name can be the full name listed by the BOX column

[truncated]
