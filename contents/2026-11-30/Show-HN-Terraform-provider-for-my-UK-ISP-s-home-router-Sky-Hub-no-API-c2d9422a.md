---
source: "https://github.com/fredericgermain/terraform-provider-skyhub"
hn_url: "https://news.ycombinator.com/item?id=50700635"
title: "Show HN: Terraform provider for my UK ISP's home router (Sky Hub, no API)"
article_title: "GitHub - fredericgermain/terraform-provider-skyhub: Unofficial Terraform provider for the Sky Hub (Sagemcom SR200) router: drives the reverse-engineered admin UI. LAN-only. · GitHub"
image: "https://opengraph.githubassets.com/83535ea6f88f00185f842bf5e88954a5b83f7e4bf2e076f4b95102f1d2b23d8d/fredericgermain/terraform-provider-skyhub"
author: "sedak"
captured_at: "2026-11-30T15:09:52Z"
capture_tool: "hn-digest"
hn_id: 50700635
score: 2
comments: 1
posted_at: "2026-11-30T14:57:38Z"
tags:
  - hacker-news
---

# Show HN: Terraform provider for my UK ISP's home router (Sky Hub, no API)

- HN: [50700635](https://news.ycombinator.com/item?id=50700635)
- Source: [github.com](https://github.com/fredericgermain/terraform-provider-skyhub)
- Score: 2
- Comments: 1
- Posted: 2026-11-30T14:57:38Z

## Translation

Title: Show HN: Terraform provider for my UK ISP's home router (Sky Hub, no API)
Article title: GitHub - fredericgermain/terraform-provider-skyhub: Unofficial Terraform provider for the Sky Hub (Sagemcom SR200) router: drives the reverse-engineered admin UI. LAN-only. · GitHub
Description: Unofficial Terraform provider for the Sky Hub (Sagemcom SR200) router: drives the reverse-engineered admin UI. LAN-only. - fredericgermain/terraform-provider-skyhub

Article text:
GitHub - fredericgermain/terraform-provider-skyhub: Unofficial Terraform provider for the Sky Hub (Sagemcom SR200) router: drives the reverse-engineered admin UI. LAN-only. · GitHub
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
fredericgermain
terraform-provider-skyhub Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Unofficial Terraform provider for the Sky Hub (Sagemcom SR200) router: drives the reverse-engineered admin UI. LAN-only.
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
22 Commits 22 Commits Folders and files
.github .github docs docs examples examples internal/ provider internal/ provider templates templates tools tools .gitignore .gitignore .goreleaser.yml .goreleaser.yml AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CLAUDE.md CLAUDE.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md go.mod go.mod go.sum go.sum main.go main.go terraform-registry-manifest.json terraform-registry-manifest.json View all files Repository files navigation
Terraform provider for the Sky Hub (Sagemcom SR200 family) home router. The hub has no API;
the provider drives its admin web UI (HTTP Digest auth, HTML forms, per-page CSRF sessionKey )
through the skyhub Go library.
Every request to the hub is serialised by the client library, so Terraform's parallel applies
are safe without -parallelism=1 .
Runs on your LAN. The hub's admin UI is only reachable from the home network (default
http://192.168.0.1/ ), so Terraform must run where it can reach the hub, on the same local
network. There is no remote or cloud endpoint.
Disclaimer. Unofficial, independent project, not affiliated with, endorsed by or supported
by Sky UK Ltd or Sagemcom; "Sky" and "Sky Hub" are trademarks of their respective owners. It
drives the router's undocumented admin web UI, which a firmware update can change or break at
any time. Use at your own risk, with no warranty (see LICENSE ): a bad or interrupted apply
can leave the hub mis-configured (including a radio that comes back advertising WEP instead of
WPA2, which blocks WPA2-only devices until the hub is rebooted) or, worst case, needing a factory
reset. Aimed at people comfortable with Terraform and what can go wrong: back up the hub's config
first with the skyhub CLI's backup command, at
least while you are getting to know it.
terraform {
required_providers {
skyhub = { source = " fredericgermain/skyhub " }
}
}
provider "skyhub" {
endpoint = " http://192.168.0.1/ " # default (factory address)
# username / password default to SKYHUB_USER / SKYHUB_PASSWORD,
# then the credentials file (~/skyhub with USER= and PASSWORD= lines).
# credentials_file = "/etc/skyhub-creds"
# timeout = 30
}
Resources
Resource
Purpose
Import id
skyhub_dhcp_reservation
Address reservation (MAC to IPv4)
aa:bb:cc:dd:ee:ff
skyhub_service
Custom port service used by firewall rules
service name
skyhub_firewall_rule
Inbound/outbound rule (v4 or v6), action, addresses, logging, enabled, position
in/4/SvcC
skyhub_lan
LAN IP, netmask, DHCP pool (singleton; changes restart the hub)
default
skyhub_wan
Router mode, MTU, DMZ, WAN ping
default
skyhub_upnp
UPnP on/off and advertisement settings
default
skyhub_alg
SIP / H.323 ALG
default
skyhub_ethernet
LAN port mode (changes reboot the hub)
default
skyhub_firewall_globals
IPv6 firewall, IPsec passthrough, inbound ICMPv6 echo
default
skyhub_wireless
One band: on/off, SSID, hidden, channel, bandwidth, WPA2 key (write-only)
2.4 or 5
skyhub_admin_password
The admin password (write-only); the provider switches to it mid-run
admin
Data sources: skyhub_attached_devices , skyhub_system_stats , skyhub_wan_status .
# The LAN network and DHCP pool (singleton; changing it restarts the hub).
resource "skyhub_lan" "this" {
ip = " 192.168.50.1 "
netmask = " 255.255.255.0 "
dhcp_enabled = true
dhcp_pool_start = " 192.168.50.2 "
dhcp_pool_end = " 192.168.50.254 "
}
# Address reservation (MAC to IPv4). The ip must fall inside the pool above;
# name is the hub's label (max 17 characters).
resource "skyhub_dhcp_reservation" "nas" {
mac = " aa:bb:cc:dd:ee:ff "
ip = " 192.168.50.20 "
name = " nas "
}
resource "skyhub_service" "ssh_alt" {
name = " SvcC "
protocol = " tcp "
start_port = 7003
}
resource "skyhub_firewall_rule" "ssh_in" {
direction = " in "
service = skyhub_service . ssh_alt . name
action = " allow_always "
lan_start_ip = " 192.168.50.20 "
}
resource "skyhub_upnp" "this" {
enabled = false
}
# One resource per band; band is "2.4" or "5". The WPA2 key is write-only
# (see skyhub_wireless for the psk_wo / psk_wo_version pattern).
resource "skyhub_wireless" "band_2g4" {
band = " 2.4 "
enabled = true
ssid = " my-network "
channel = 0 # auto
bandwidth = " 20 "
psk_wo = var . wifi_psk
psk_wo_version = 1
}
resource "skyhub_wireless" "band_5g" {
band = " 5 "
enabled = true
ssid = " my-network "
channel = 36
bandwidth = " 80 "
psk_wo = var . wifi_psk
psk_wo_version = 1
}
Singleton resources ( skyhub_lan , skyhub_wan , skyhub_upnp , skyhub_alg , skyhub_ethernet )
always have id default ; destroying them only removes them from state. Firewall rules are
identified by direction, IP version and service name; changing action , addresses or logging
deletes and re-adds the rule, while enabled and position are applied through the list page.
The hub renders every rule as enabled; the provider reads the real flag from the hub's stored
bitmask.
Nothing in this provider reboots, factory-resets or upgrades the hub. skyhub_ethernet and
skyhub_lan changes are the only ones that make the hub restart itself, and the docs say so.
A wireless save can also, rarely, leave a band advertising WEP instead of WPA2: WPA2-only devices
then cannot join until the hub is rebooted. The cause is not confirmed (the hub's own firmware, or
something this tooling pokes at the wrong moment), and recovery is outside this provider, with the
skyhub CLI's reboot or the hub UI.
When a skyhub_lan change restarts the hub onto a new address, the provider keeps the planned
values, warns, and does not read back: renew your lease and run again against the new endpoint.
skyhub_ethernet changes wait until the hub is back. Secrets ( psk_wo , password_wo ) are
write-only attributes (Terraform 1.11+): they are sent when the resource is created or its
*_wo_version changes, and never stored in state.
terraform {
required_providers {
skyhub = {
source = " fredericgermain/skyhub "
version = " ~> 0.4 "
}
}
}
Releases are signed (key 1B8A911E7B863F3C562D0D0FAA5EDE96582B2D47 ); terraform init verifies them.
To run Terraform against a local build instead of the Registry:
# ~/.terraformrc
provider_installation {
dev_overrides {
" fredericgermain/skyhub " = " /home/fred/go/bin "
}
direct {}
}
go install . # builds terraform-provider-skyhub into $GOPATH/bin
go test ./... # against the fake hub (fixtures from ../skyhub)
TF_ACC=1 SKYHUB_LIVE=1 go test ./internal/provider -run TestAccLive -v -timeout 20m # live, throwaway entries only
go generate ./... # regenerate docs/
With dev_overrides , terraform plan in examples/provider needs no terraform init .
Unofficial Terraform provider for the Sky Hub (Sagemcom SR200) router: drives the reverse-engineered admin UI. LAN-only.
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Unofficial Terraform provider for the Sky Hub (Sagemcom SR200) router: drives the reverse-engineered admin UI. LAN-only. - fredericgermain/terraform-provider-skyhub

GitHub - fredericgermain/terraform-provider-skyhub: Unofficial Terraform provider for the Sky Hub (Sagemcom SR200) router: drives the reverse-engineered admin UI. LAN-only. · GitHub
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
fredericgermain
terraform-provider-skyhub Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Unofficial Terraform provider for the Sky Hub (Sagemcom SR200) router: drives the reverse-engineered admin UI. LAN-only.
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
22 Commits 22 Commits Folders and files
.github .github docs docs examples examples internal/ provider internal/ provider templates templates tools tools .gitignore .gitignore .goreleaser.yml .goreleaser.yml AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CLAUDE.md CLAUDE.md LICENSE LICENSE README.md README.md SECURITY.md SECURITY.md go.mod go.mod go.sum go.sum main.go main.go terraform-registry-manifest.json terraform-registry-manifest.json View all files Repository files navigation
Terraform provider for the Sky Hub (Sagemcom SR200 family) home router. The hub has no API;
the provider drives its admin web UI (HTTP Digest auth, HTML forms, per-page CSRF sessionKey )
through the skyhub Go library.
Every request to the hub is serialised by the client library, so Terraform's parallel applies
are safe without -parallelism=1 .
Runs on your LAN. The hub's admin UI is only reachable from the home network (default
http://192.168.0.1/ ), so Terraform must run where it can reach the hub, on the same local
network. There is no remote or cloud endpoint.
Disclaimer. Unofficial, independent project, not affiliated with, endorsed by or supported
by Sky UK Ltd or Sagemcom; "Sky" and "Sky Hub" are trademarks of their respective owners. It
drives the router's undocumented admin web UI, which a firmware update can change or break at
any time. Use at your own risk, with no warranty (see LICENSE ): a bad or interrupted apply
can leave the hub mis-configured (including a radio that comes back advertising WEP instead of
WPA2, which blocks WPA2-only devices until the hub is rebooted) or, worst case, needing a factory
reset. Aimed at people comfortable with Terraform and what can go wrong: back up the hub's config
first with the skyhub CLI's backup command, at
least while you are getting to know it.
terraform {
required_providers {
skyhub = { source = " fredericgermain/skyhub " }
}
}
provider "skyhub" {
endpoint = " http://192.168.0.1/ " # default (factory address)
# username / password default to SKYHUB_USER / SKYHUB_PASSWORD,
# then the credentials file (~/skyhub with USER= and PASSWORD= lines).
# credentials_file = "/etc/skyhub-creds"
# timeout = 30
}
Resources
Resource
Purpose
Import id
skyhub_dhcp_reservation
Address reservation (MAC to IPv4)
aa:bb:cc:dd:ee:ff
skyhub_service
Custom port service used by firewall rules
service name
skyhub_firewall_rule
Inbound/outbound rule (v4 or v6), action, addresses, logging, enabled, position
in/4/SvcC
skyhub_lan
LAN IP, netmask, DHCP pool (singleton; changes restart the hub)
default
skyhub_wan
Router mode, MTU, DMZ, WAN ping
default
skyhub_upnp
UPnP on/off and advertisement settings
default
skyhub_alg
SIP / H.323 ALG
default
skyhub_ethernet
LAN port mode (changes reboot the hub)
default
skyhub_firewall_globals
IPv6 firewall, IPsec passthrough, inbound ICMPv6 echo
default
skyhub_wireless
One band: on/off, SSID, hidden, channel, bandwidth, WPA2 key (write-only)
2.4 or 5
skyhub_admin_password
The admin password (write-only); the provider switches to it mid-run
admin
Data sources: skyhub_attached_devices , skyhub_system_stats , skyhub_wan_status .
# The LAN network and DHCP pool (singleton; changing it restarts the hub).
resource "skyhub_lan" "this" {
ip = " 192.168.50.1 "
netmask = " 255.255.255.0 "
dhcp_enabled = true
dhcp_pool_start = " 192.168.50.2 "
dhcp_pool_end = " 192.168.50.254 "
}
# Address reservation (MAC to IPv4). The ip must fall inside the pool above;
# name is the hub's label (max 17 characters).
resource "skyhub_dhcp_reservation" "nas" {
mac = " aa:bb:cc:dd:ee:ff "
ip = " 192.168.50.20 "
name = " nas "
}
resource "skyhub_service" "ssh_alt" {
name = " SvcC "
protocol = " tcp "
start_port = 7003
}
resource "skyhub_firewall_rule" "ssh_in" {
direction = " in "
service = skyhub_service . ssh_alt . name
action = " allow_always "
lan_start_ip = " 192.168.50.20 "
}
resource "skyhub_upnp" "this" {
enabled = false
}
# One resource per band; band is "2.4" or "5". The WPA2 key is write-only
# (see skyhub_wireless for the psk_wo / psk_wo_version pattern).
resource "skyhub_wireless" "band_2g4" {
band = " 2.4 "
enabled = true
ssid = " my-network "
channel = 0 # auto
bandwidth = " 20 "
psk_wo = var . wifi_psk
psk_wo_version = 1
}
resource "skyhub_wireless" "band_5g" {
band = " 5 "
enabled = true
ssid = " my-network "
channel = 36
bandwidth = " 80 "
psk_wo = var . wifi_psk
psk_wo_version = 1
}
Singleton resources ( skyhub_lan , skyhub_wan , skyhub_upnp , skyhub_alg , skyhub_ethernet )
always have id default ; destroying them only removes them from state. Firewall rules are
identified by direction, IP version and service name; changing action , addresses or logging
deletes and re-adds the rule, while enabled and position are applied through the list page.
The hub renders every rule as enabled; the provider reads the real flag from the hub's stored
bitmask.
Nothing in this provider reboots, factory-resets or upgrades the hub. skyhub_ethernet and
skyhub_lan changes are the only ones that make the hub restart itself, and the docs say so.
A wireless save can also, rarely, leave a band advertising WEP instead of WPA2: WPA2-only devices
then cannot join until the hub is rebooted. The cause is not confirmed (the hub's own firmware, or
something this tooling pokes at the wrong moment), and recovery is outside this provider, with the
skyhub CLI's reboot or the hub UI.
When a skyhub_lan change restarts the hub onto a new address, the provider keeps the planned
values, warns, and does not read back: renew your lease and run again against the new endpoint.
skyhub_ethernet changes wait until the hub is back. Secrets ( psk_wo , password_wo ) are
write-only attributes (Terraform 1.11+): they are sent when the resource is created or its
*_wo_version changes, and never stored in state.
terraform {
required_providers {
skyhub = {
source = " fredericgermain/skyhub "
version = " ~> 0.4 "
}
}
}
Releases are signed (key 1B8A911E7B863F3C562D0D0FAA5EDE96582B2D47 ); terraform init verifies them.
To run Terraform against a local build instead of the Registry:
# ~/.terraformrc
provider_installation {
dev_overrides {
" fredericgermain/skyhub " = " /home/fred/go/bin "
}
direct {}
}
go install . # builds terraform-provider-skyhub into $GOPATH/bin
go test ./... # against the fake hub (fixtures from ../skyhub)
TF_ACC=1 SKYHUB_LIVE=1 go test ./internal/provider -run TestAccLive -v -timeout 20m # live, throwaway entries only
go generate ./... # regenerate docs/
With dev_overrides , terraform plan in examples/provider needs no terraform init .
Unofficial Terraform provider for the Sky Hub (Sagemcom SR200) router: drives the reverse-engineered admin UI. LAN-only.
Readme MIT license Security policy
Security policy Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
