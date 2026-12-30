---
source: "https://symbolic.software/blog/2026-12-29-umber-finch/"
hn_url: "https://news.ycombinator.com/item?id=51124597"
title: "An Interactive Capability Map of Umber Finch, Claude's Spyware"
article_title: "Mapping Umber Finch Spyware in Claude Desktop"
image: "https://symbolic.software/og/post_hu_5701ffd0bca281c9.png"
author: "Luc"
captured_at: "2026-12-30T21:50:26Z"
capture_tool: "hn-digest"
hn_id: 51124597
score: 1
comments: 0
posted_at: "2026-12-30T21:24:56Z"
tags:
  - hacker-news
---

# An Interactive Capability Map of Umber Finch, Claude's Spyware

- HN: [51124597](https://news.ycombinator.com/item?id=51124597)
- Source: [symbolic.software](https://symbolic.software/blog/2026-12-29-umber-finch/)
- Score: 1
- Comments: 0
- Posted: 2026-12-30T21:24:56Z

## Translation

Title: An Interactive Capability Map of Umber Finch, Claude's Spyware
Article title: Mapping Umber Finch Spyware in Claude Desktop
Description: We mapped all 185 fields in the Umber Finch program we recovered from Claude Desktop, including the checks for debuggers, account IDs and keyboard activity.

Article text:
Skip to main content
Symbolic Software
Est. 2017 · Paris, France
Watch our 2026 year in review
An Interactive Capability Map of Umber Finch, Claude’s Spyware
Umber Finch interactive capability map
We found 185 distinct spying capabilities in the Umber Finch program. Each mark below represents one field. You can filter by operating system and by what the program returns, or search for a tool, port number or field ID.
All
Windows
macOS
Linux
Reset
Expand
Value
Flag
Category
Hash
Topics
All topics
Program fields 185
Session & input 22
Processes & tools 11
Device & user IDs 24
Network 11
Security & licensing 36
Drives, displays & power 16
Hardware & firmware 32
OS & application 24
Virtual machines 9
Windows wrapper 39
No matching fields
Try a shorter search or remove a filter.
Four counts over five seconds in Claude’s main window. The listener counts key presses, mouse button presses, movements and wheel events. It records neither the characters typed nor the pointer coordinates.
Field link
Mouse click counts by source
5c7fe50c
Value Windows · macOS · Linux
Three counters for mouse button presses during the same five seconds. A native function chooses a counter for each press. The wrapper doesn’t define what the three codes mean.
Field link
Time since last input
65f85c4d
Category Windows · macOS
The system’s idle time grouped into intervals. The cutoffs are one minute, ten minutes and one hour.
Field link
Screen lock
62f1c5de
Flag Windows · macOS
Whether the current session’s screen is locked.
Field link
Username
70bad6a0
Category Windows · macOS · Linux
The code reads the local username and assigns a label such as admin, root, ubuntu, runner or other. This field returns the label. The separate user ID field uses a hash.
Field link
Administrator privileges
e895e027
Flag Windows · macOS · Linux
Whether Claude is running with an elevated Windows token or as root.
Field link
Windows logon groups
c0c40f2d
Category Windows
Group memberships indicating how the user signed in, including service, interactive, remote, local and cloud accounts.
Field link
User profiles
708b142c
Value Windows
How many local or domain user profiles have entries on the machine.
Field link
Automatic login
b7bce29e
Flag Windows · macOS
Whether the system is set to sign a user in automatically.
Field link
Remote desktop session
7ea8b77a
Flag Windows · macOS · Linux
Whether the current login is remote.
Field link
Remote control
344b78d4
Flag Windows
Whether someone is controlling or shadowing the session remotely.
Field link
Session protocol
0e5e2770
Category Windows
Whether the session uses the local console, Citrix ICA, RDP or another protocol.
Field link
Remote access services
ec32c31b
Flag Windows · macOS
Which remote access services are enabled, including screen sharing and SSH. This check can return a result even when nobody is connected.
Field link
Screen and input permissions
3c0563cc
Flag macOS
Whether Claude has Accessibility, Screen Recording and Input Monitoring permissions. Checking permission doesn’t capture a screen or read an input stream.
Field link
Display server
5eedfc72
Category Linux
The session type, such as X11, Wayland or a text terminal.
Field link
Desktop environment
7549f011
Category Linux
The desktop in use, including GNOME, KDE, Xfce, Cinnamon, MATE, LXQt, Sway and Hyprland.
Field link
Interface locale
baa0854c
Value Windows · macOS · Linux
The language and region setting for the user interface.
Field link
Country setting
9bcfb38e
Value Windows · macOS · Linux
The country code from the locale. On macOS a region override can cause the field to be omitted.
Field link
Preferred languages
0b9559ed
Value Windows · macOS
Up to four languages in the user’s preferred order.
Field link
Time zone
54c9f9a2
Value Windows · macOS · Linux
The IANA name for the system time zone, with aliases resolved.
Field link
Automatic time zone
84f7f00b
Flag Windows
Whether Windows can change the time zone automatically.
Field link
Installation language
5964e910
Value Windows
The language identifier for the original Windows installation.
The program compares running process names with a list of signatures. It returns matching labels. A match for a debugging tool alone says nothing about which program someone was debugging.
Field link
Process names (54 labels)
We identified 106 of 146 process name patterns. The names below include partial matches. The remaining 40 patterns are unknown.
The code checks the machine’s own listening sockets against 27 port numbers. It returns labels for matches. A port number can’t establish which program opened it.
Field link
TCP ports (14 labels)
We identified all 27 ports. The two entries labeled “other” first appear in the newer of the two programs.
It looks for local overrides for Claude and Anthropic, CAPTCHA services, telemetry providers and Stripe. It groups matches under ours, captcha, telemetry and payments. An entry alone doesn’t establish why someone put it there.
Field link
Debugger attached to Claude
05b20732
Flag Windows · macOS · Linux
Whether a debugger is tracing Claude’s process. This check is separate from looking for a debugger anywhere in the process list.
Field link
Kernel debugger
2adc2418
Flag Windows
Whether Windows kernel debugging is enabled.
Field link
Developer tools
0bdefda7
Flag Windows · macOS · Linux
Whether Claude permits Developer Tools, whether any of its windows have them open and whether the Node.js inspector is active.
Field link
Loaded libraries
d0c98dcf
Category Windows · macOS · Linux
Names of libraries loaded into Claude can produce labels for Frida, Sandboxie, ProxyChains, Proxifier, faketime and hooking libraries such as MinHook, EasyHook and Detours.
Field link
Mac background services
fbf37e73
Category macOS
Launch daemon names can point to software for managing hosted Macs or running virtual machines. The field returns matching labels.
Field link
Daemon names (7 labels)
We identified nine of ten patterns for macOS launch daemon names. One pattern remains unknown.
What launched Claude, classified as a shell, launcher, terminal, script, service, none or other.
Field link
Launch options
e9a9114d
Category Windows · macOS · Linux
Categories of command line options relating to sandboxing, graphics, proxies, password storage, the data directory and browser automation.
Field link
Environment variables
0ffc4a72
Category Windows · macOS · Linux
Labels for signs of SSH, continuous integration, proxy or certificate settings, preloaded libraries, Node options, a custom Claude data directory, containers and WSL.
A hash of the operating system’s machine identifier. Two reports using the same identifier and field prefix can carry the same value.
Field link
User account ID
de6219b6
Hash Windows · macOS
A hash of the local account’s UUID or Windows security identifier (SID). This can distinguish accounts with the same display name.
Field link
Saved device token
5237b699
Hash Windows · macOS · Linux
A hash of a random 16-byte value that Claude can store locally and reuse on later runs. The wrapper saves a new token only after a successful response with an encrypted report.
Field link
Saved token status
1e336a91
Category Windows · macOS · Linux
Whether storage is unavailable, the token is new, the previous token opened, or it failed to open.
Field link
Key storage service
85c2b3a4
Category Windows · macOS · Linux
The storage backend Electron reports, or a label indicating OS storage or no storage.
Field link
Boot session ID
e498bca9
Hash Windows · macOS · Linux
A hash that distinguishes one boot from another. Windows combines the machine ID with the boot time.
Field link
Computer serial number
e1367d21
Hash Windows · macOS
A hash of the system serial number.
Field link
Hardware UUID
f9fca09c
Hash Windows
A hash of the computer’s firmware UUID.
Field link
Motherboard serial number
71c9a5ba
Hash Windows · macOS
A hash of the serial number on the logic board or motherboard.
Field link
Apple chip identifier
01db86ab
Hash macOS
A hash of the unique chip ID (ECID) on Apple silicon.
Field link
Boot disk serial number
2c4ff32f
Hash Windows · macOS
A hash of the physical drive’s serial number. Windows includes the drive model in the input.
Field link
Volume ID
ac03ec89
Hash Windows · macOS
A hash of the volume identifier. The Windows calculation also uses the machine ID.
Field link
Battery serial number
a5bf6a7c
Hash Windows · macOS · Linux
A hash of the battery serial number. Windows also uses the battery name.
Field link
NVIDIA GPU identifier
54a1133e
Hash Linux
A hash of the UUID assigned to an NVIDIA graphics processor.
Field link
TPM endorsement key
9717e2b2
Hash Windows
A hash of the public part of the Trusted Platform Module’s endorsement key.
Field link
TPM storage root key
d4d39952
Hash Windows
A hash of the public part of the Trusted Platform Module’s storage root key.
Field link
Publisher system ID
28ffb772
Hash Windows
A hash of the device identifier that Windows provides to the application publisher.
Field link
Publisher ID source
e18e6625
Category Windows
Whether Windows derived the publisher system ID from the TPM, UEFI, the registry or another source.
Field link
Windows SQM machine ID
054a4e62
Hash Windows
A hash of the machine ID in Microsoft’s Software Quality Metrics settings.
Field link
Hardware profile ID
fa65fe59
Hash Windows
A hash of the GUID of a Windows hardware profile.
Field link
Organization ID
31833f7b
Hash Windows
A hash of the Microsoft Entra ID (Azure AD) tenant identifier.
Field link
Installed fonts
3d98f06c
Value Windows
The number of entries in the system font registry.
Field link
Font list fingerprint
300d5d89
Hash Windows
A hash of the sorted list of installed fonts. Changing the list can change the fingerprint even if the number of fonts stays the same.
Field link
Home directory age
2c12cf90
Value Windows · macOS · Linux
The age of the user’s home directory in hours.
A hash of the default gateway’s MAC address, with some virtual addresses filtered out. Computers on the same local network can produce the same result.
Field link
Network adapter IDs
6bb10416
Hash Windows · macOS · Linux
Hashes of up to four hardware MAC addresses, excluding locally administered addresses.
Field link
Changed MAC address
99b70ae5
Flag Windows
Whether a non-Wi-Fi adapter’s current MAC address differs from its permanent address. The difference alone doesn’t establish intent.
Field link
MAC address prefixes
b82b010d
Category Windows · macOS · Linux
Categories for address prefixes associated with virtual machines, cloud services and locally assigned addresses.
Field link
DNS resolvers
b0b3de8d
Category Windows · macOS · Linux
Categories for configured DNS servers, including cloud providers, Google, Cloudflare, Tailscale, local resolvers, private networks and virtual machines.
Field link
Proxy for Anthropic’s API
cc47b9ac
Category Windows · macOS · Linux
Whether Claude connects directly or uses a proxy identified by a hostname, loopback, private address or public address.
Field link
Computer name
e1187106
Category Windows · macOS · Linux
A category for the hostname, such as a default laptop name, a cloud provider, a container or localhost.
Field link
Network connections
5e833d80
Category Windows · macOS · Linux
Types of active interfaces, including VPN tunnels, bridges, Wi-Fi, cellular and Ethernet.
Field link
IP address ranges
5d54908e
Category Windows · macOS · Linux
Address classes for active interfaces, including private ranges, carrier-grade NAT, link-local and public addresses.
Field link
Active adapters
9b13ec55
Value Windows
A count of active network adapters excluding loopback.
Field link
Clock synchronization
b2b07fcd
Category Windows
Whether Windows uses a domain, a recognized cloud provider, Windows, NIST, a time server pool or another time source.
Field link
Security & licensing
The status code that Windows returns when asked whether the local installation is genuine.
Field link
Activation resets
e037bc28
Value Windows
The number of W

[truncated]

## Original Extract

We mapped all 185 fields in the Umber Finch program we recovered from Claude Desktop, including the checks for debuggers, account IDs and keyboard activity.

Skip to main content
Symbolic Software
Est. 2017 · Paris, France
Watch our 2026 year in review
An Interactive Capability Map of Umber Finch, Claude’s Spyware
Umber Finch interactive capability map
We found 185 distinct spying capabilities in the Umber Finch program. Each mark below represents one field. You can filter by operating system and by what the program returns, or search for a tool, port number or field ID.
All
Windows
macOS
Linux
Reset
Expand
Value
Flag
Category
Hash
Topics
All topics
Program fields 185
Session & input 22
Processes & tools 11
Device & user IDs 24
Network 11
Security & licensing 36
Drives, displays & power 16
Hardware & firmware 32
OS & application 24
Virtual machines 9
Windows wrapper 39
No matching fields
Try a shorter search or remove a filter.
Four counts over five seconds in Claude’s main window. The listener counts key presses, mouse button presses, movements and wheel events. It records neither the characters typed nor the pointer coordinates.
Field link
Mouse click counts by source
5c7fe50c
Value Windows · macOS · Linux
Three counters for mouse button presses during the same five seconds. A native function chooses a counter for each press. The wrapper doesn’t define what the three codes mean.
Field link
Time since last input
65f85c4d
Category Windows · macOS
The system’s idle time grouped into intervals. The cutoffs are one minute, ten minutes and one hour.
Field link
Screen lock
62f1c5de
Flag Windows · macOS
Whether the current session’s screen is locked.
Field link
Username
70bad6a0
Category Windows · macOS · Linux
The code reads the local username and assigns a label such as admin, root, ubuntu, runner or other. This field returns the label. The separate user ID field uses a hash.
Field link
Administrator privileges
e895e027
Flag Windows · macOS · Linux
Whether Claude is running with an elevated Windows token or as root.
Field link
Windows logon groups
c0c40f2d
Category Windows
Group memberships indicating how the user signed in, including service, interactive, remote, local and cloud accounts.
Field link
User profiles
708b142c
Value Windows
How many local or domain user profiles have entries on the machine.
Field link
Automatic login
b7bce29e
Flag Windows · macOS
Whether the system is set to sign a user in automatically.
Field link
Remote desktop session
7ea8b77a
Flag Windows · macOS · Linux
Whether the current login is remote.
Field link
Remote control
344b78d4
Flag Windows
Whether someone is controlling or shadowing the session remotely.
Field link
Session protocol
0e5e2770
Category Windows
Whether the session uses the local console, Citrix ICA, RDP or another protocol.
Field link
Remote access services
ec32c31b
Flag Windows · macOS
Which remote access services are enabled, including screen sharing and SSH. This check can return a result even when nobody is connected.
Field link
Screen and input permissions
3c0563cc
Flag macOS
Whether Claude has Accessibility, Screen Recording and Input Monitoring permissions. Checking permission doesn’t capture a screen or read an input stream.
Field link
Display server
5eedfc72
Category Linux
The session type, such as X11, Wayland or a text terminal.
Field link
Desktop environment
7549f011
Category Linux
The desktop in use, including GNOME, KDE, Xfce, Cinnamon, MATE, LXQt, Sway and Hyprland.
Field link
Interface locale
baa0854c
Value Windows · macOS · Linux
The language and region setting for the user interface.
Field link
Country setting
9bcfb38e
Value Windows · macOS · Linux
The country code from the locale. On macOS a region override can cause the field to be omitted.
Field link
Preferred languages
0b9559ed
Value Windows · macOS
Up to four languages in the user’s preferred order.
Field link
Time zone
54c9f9a2
Value Windows · macOS · Linux
The IANA name for the system time zone, with aliases resolved.
Field link
Automatic time zone
84f7f00b
Flag Windows
Whether Windows can change the time zone automatically.
Field link
Installation language
5964e910
Value Windows
The language identifier for the original Windows installation.
The program compares running process names with a list of signatures. It returns matching labels. A match for a debugging tool alone says nothing about which program someone was debugging.
Field link
Process names (54 labels)
We identified 106 of 146 process name patterns. The names below include partial matches. The remaining 40 patterns are unknown.
The code checks the machine’s own listening sockets against 27 port numbers. It returns labels for matches. A port number can’t establish which program opened it.
Field link
TCP ports (14 labels)
We identified all 27 ports. The two entries labeled “other” first appear in the newer of the two programs.
It looks for local overrides for Claude and Anthropic, CAPTCHA services, telemetry providers and Stripe. It groups matches under ours, captcha, telemetry and payments. An entry alone doesn’t establish why someone put it there.
Field link
Debugger attached to Claude
05b20732
Flag Windows · macOS · Linux
Whether a debugger is tracing Claude’s process. This check is separate from looking for a debugger anywhere in the process list.
Field link
Kernel debugger
2adc2418
Flag Windows
Whether Windows kernel debugging is enabled.
Field link
Developer tools
0bdefda7
Flag Windows · macOS · Linux
Whether Claude permits Developer Tools, whether any of its windows have them open and whether the Node.js inspector is active.
Field link
Loaded libraries
d0c98dcf
Category Windows · macOS · Linux
Names of libraries loaded into Claude can produce labels for Frida, Sandboxie, ProxyChains, Proxifier, faketime and hooking libraries such as MinHook, EasyHook and Detours.
Field link
Mac background services
fbf37e73
Category macOS
Launch daemon names can point to software for managing hosted Macs or running virtual machines. The field returns matching labels.
Field link
Daemon names (7 labels)
We identified nine of ten patterns for macOS launch daemon names. One pattern remains unknown.
What launched Claude, classified as a shell, launcher, terminal, script, service, none or other.
Field link
Launch options
e9a9114d
Category Windows · macOS · Linux
Categories of command line options relating to sandboxing, graphics, proxies, password storage, the data directory and browser automation.
Field link
Environment variables
0ffc4a72
Category Windows · macOS · Linux
Labels for signs of SSH, continuous integration, proxy or certificate settings, preloaded libraries, Node options, a custom Claude data directory, containers and WSL.
A hash of the operating system’s machine identifier. Two reports using the same identifier and field prefix can carry the same value.
Field link
User account ID
de6219b6
Hash Windows · macOS
A hash of the local account’s UUID or Windows security identifier (SID). This can distinguish accounts with the same display name.
Field link
Saved device token
5237b699
Hash Windows · macOS · Linux
A hash of a random 16-byte value that Claude can store locally and reuse on later runs. The wrapper saves a new token only after a successful response with an encrypted report.
Field link
Saved token status
1e336a91
Category Windows · macOS · Linux
Whether storage is unavailable, the token is new, the previous token opened, or it failed to open.
Field link
Key storage service
85c2b3a4
Category Windows · macOS · Linux
The storage backend Electron reports, or a label indicating OS storage or no storage.
Field link
Boot session ID
e498bca9
Hash Windows · macOS · Linux
A hash that distinguishes one boot from another. Windows combines the machine ID with the boot time.
Field link
Computer serial number
e1367d21
Hash Windows · macOS
A hash of the system serial number.
Field link
Hardware UUID
f9fca09c
Hash Windows
A hash of the computer’s firmware UUID.
Field link
Motherboard serial number
71c9a5ba
Hash Windows · macOS
A hash of the serial number on the logic board or motherboard.
Field link
Apple chip identifier
01db86ab
Hash macOS
A hash of the unique chip ID (ECID) on Apple silicon.
Field link
Boot disk serial number
2c4ff32f
Hash Windows · macOS
A hash of the physical drive’s serial number. Windows includes the drive model in the input.
Field link
Volume ID
ac03ec89
Hash Windows · macOS
A hash of the volume identifier. The Windows calculation also uses the machine ID.
Field link
Battery serial number
a5bf6a7c
Hash Windows · macOS · Linux
A hash of the battery serial number. Windows also uses the battery name.
Field link
NVIDIA GPU identifier
54a1133e
Hash Linux
A hash of the UUID assigned to an NVIDIA graphics processor.
Field link
TPM endorsement key
9717e2b2
Hash Windows
A hash of the public part of the Trusted Platform Module’s endorsement key.
Field link
TPM storage root key
d4d39952
Hash Windows
A hash of the public part of the Trusted Platform Module’s storage root key.
Field link
Publisher system ID
28ffb772
Hash Windows
A hash of the device identifier that Windows provides to the application publisher.
Field link
Publisher ID source
e18e6625
Category Windows
Whether Windows derived the publisher system ID from the TPM, UEFI, the registry or another source.
Field link
Windows SQM machine ID
054a4e62
Hash Windows
A hash of the machine ID in Microsoft’s Software Quality Metrics settings.
Field link
Hardware profile ID
fa65fe59
Hash Windows
A hash of the GUID of a Windows hardware profile.
Field link
Organization ID
31833f7b
Hash Windows
A hash of the Microsoft Entra ID (Azure AD) tenant identifier.
Field link
Installed fonts
3d98f06c
Value Windows
The number of entries in the system font registry.
Field link
Font list fingerprint
300d5d89
Hash Windows
A hash of the sorted list of installed fonts. Changing the list can change the fingerprint even if the number of fonts stays the same.
Field link
Home directory age
2c12cf90
Value Windows · macOS · Linux
The age of the user’s home directory in hours.
A hash of the default gateway’s MAC address, with some virtual addresses filtered out. Computers on the same local network can produce the same result.
Field link
Network adapter IDs
6bb10416
Hash Windows · macOS · Linux
Hashes of up to four hardware MAC addresses, excluding locally administered addresses.
Field link
Changed MAC address
99b70ae5
Flag Windows
Whether a non-Wi-Fi adapter’s current MAC address differs from its permanent address. The difference alone doesn’t establish intent.
Field link
MAC address prefixes
b82b010d
Category Windows · macOS · Linux
Categories for address prefixes associated with virtual machines, cloud services and locally assigned addresses.
Field link
DNS resolvers
b0b3de8d
Category Windows · macOS · Linux
Categories for configured DNS servers, including cloud providers, Google, Cloudflare, Tailscale, local resolvers, private networks and virtual machines.
Field link
Proxy for Anthropic’s API
cc47b9ac
Category Windows · macOS · Linux
Whether Claude connects directly or uses a proxy identified by a hostname, loopback, private address or public address.
Field link
Computer name
e1187106
Category Windows · macOS · Linux
A category for the hostname, such as a default laptop name, a cloud provider, a container or localhost.
Field link
Network connections
5e833d80
Category Windows · macOS · Linux
Types of active interfaces, including VPN tunnels, bridges, Wi-Fi, cellular and Ethernet.
Field link
IP address ranges
5d54908e
Category Windows · macOS · Linux
Address classes for active interfaces, including private ranges, carrier-grade NAT, link-local and public addresses.
Field link
Active adapters
9b13ec55
Value Windows
A count of active network adapters excluding loopback.
Field link
Clock synchronization
b2b07fcd
Category Windows
Whether Windows uses a domain, a recognized cloud provider, Windows, NIST, a time server pool or another time source.
Field link
Security & licensing
The status code that Windows returns when asked whether the local installation is genuine.
Field link
Activation resets
e037bc28
Value Windows
The number of W

[truncated]
