---
source: "https://github.com/macstab/gve-hwgro-data-loss"
hn_url: "https://news.ycombinator.com/item?id=50982643"
title: "Ubuntu's 7.0 GCP kernel trims received TCP payload when hardware GRO is on"
article_title: "GitHub - macstab/gve-hwgro-data-loss: gve (DQO) with rx-gro-hw on: received TCP payload silently discarded. Report and kernel-only reproducer. · GitHub"
image: "https://opengraph.githubassets.com/5dd5c4e551c94a29efcfe9f01e3eb83e49b33386fee47ada0a4a65693725f27d/macstab/gve-hwgro-data-loss"
author: "nolem"
captured_at: "2026-12-20T23:06:50Z"
capture_tool: "hn-digest"
hn_id: 50982643
score: 2
comments: 0
posted_at: "2026-12-20T22:36:38Z"
tags:
  - hacker-news
---

# Ubuntu's 7.0 GCP kernel trims received TCP payload when hardware GRO is on

- HN: [50982643](https://news.ycombinator.com/item?id=50982643)
- Source: [github.com](https://github.com/macstab/gve-hwgro-data-loss)
- Score: 2
- Comments: 0
- Posted: 2026-12-20T22:36:38Z

## Translation

Title: Ubuntu's 7.0 GCP kernel trims received TCP payload when hardware GRO is on
Article title: GitHub - macstab/gve-hwgro-data-loss: gve (DQO) with rx-gro-hw on: received TCP payload silently discarded. Report and kernel-only reproducer. · GitHub
Description: gve (DQO) with rx-gro-hw on: received TCP payload silently discarded. Report and kernel-only reproducer. - macstab/gve-hwgro-data-loss

Article text:
GitHub - macstab/gve-hwgro-data-loss: gve (DQO) with rx-gro-hw on: received TCP payload silently discarded. Report and kernel-only reproducer. · GitHub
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
macstab
gve-hwgro-data-loss Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
gve (DQO) with rx-gro-hw on: received TCP payload silently discarded. Report and kernel-only reproducer.
Readme MIT license Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
8 Commits 8 Commits Folders and files
evidence evidence repro repro tools tools .gitignore .gitignore LICENSE LICENSE README.md README.md View all files Repository files navigation
gve (DQO) with rx-gro-hw on: TCP payload silently discarded on the receiver
Am I affected? On the receiving VM:
IF=$(ip route show default | awk '{print $5; exit}')
ethtool -i "$IF" | grep '^driver' # driver: gve
ethtool -k "$IF" | grep rx-gro-hw # rx-gro-hw: on (not "[fixed]")
cat /proc/version_signature # Ubuntu 7.0.0-10xx.*-gcp
All three as shown, on a linux-gcp-7.0 kernel whose changelog lacks
"gve: fix SW coalescing when hw-GRO is used": affected.
Workaround: sudo ethtool -K "$IF" rx-gro-hw off (not persistent across reboots;
see "Workaround").
Reproduce: repro/README.md (two VMs, about 15 minutes, 2-second load).
Track the fix: https://bugs.launchpad.net/bugs/2193565
Read the full article: Received, then destroyed: Ubuntu's Google Cloud kernel silently cuts up to 61 KB off TCP packets it already holds
(Medium), or the shorter version on LinkedIn .
Affected: Ubuntu's linux-gcp-7.0 package (noble), measured on 7.0.0-1021-gcp,
the newest published version (7.0.0-1021.23~24.04.1; nothing newer in
-proposed). Details under "Affected kernels".
Not affected by default: mainline v7.0 and linux-7.0.y, where gve advertises
LRO, off by default, and no hardware GRO.
Fixed upstream: ea4c1176871f (v7.1) closes the path described here;
bda3c8381653 (v7.4-rc5, stable 7.3.10) completes the gso_segs fix.
Stable 6.18.69 (2026-12-19) carries ea4c1176871f, 0c7025fd24db and
bda3c8381653.
Not yet in any published or proposed linux-gcp-7.0 package. Reported to
Ubuntu as Launchpad bug #2193565:
https://bugs.launchpad.net/bugs/2193565
Write-up: the full article with the source walk-through is on Medium:
https://medium.com/@schnapka.christian/received-then-destroyed-ubuntus-google-cloud-kernel-silently-cuts-up-to-61-kb-off-tcp-packets-it-a99a6388ab9d
A shorter version is on LinkedIn:
https://www.linkedin.com/pulse/your-google-cloud-vm-received-tcp-data-kernel-threw-away-schnapka-4d95e
Related prior report: issue #103 of GoogleCloudPlatform/compute-virtual-ethernet-linux
(forwarded traffic, closed).
GoogleCloudPlatform/compute-virtual-ethernet-linux#103
This report describes a second failure path on locally delivered traffic;
see "Relation to issue #103".
Path
What it is
README.md
This report: affected kernels, all runs, evidence, mechanism, not proven
repro/rsc_send.c
Sender: serves N-second byte streams with MSG_MORE on a port until Ctrl-C
repro/rsc_recv.c
Receiver: opens C connections, verifies every byte, sends a 32-byte request every I µs
repro/trim.bt
bpftrace: gso_segs of hardware-merged packets, and what ___pskb_trim cuts, with stack
repro/README.md
Step-by-step reproduction, expected output, cleanup
evidence/trace-7.0-first-session.txt
bpftrace output of run b1 (153,860 packets with gso_segs 0, 4,160 trims)
evidence/holes-in-full.txt
Three loss holes: sender and receiver packets around each
evidence/source-7.0-receiver.txt , evidence/source-7.3-receiver.txt
Source and module checks of the 7.0 and 7.3 receivers
tools/pcap.py
Minimal pcap reader and IPv4/TCP parser used by the other tools
tools/hole.py
Matches a sender and a receiver capture: holes, loss vs reordering, trimmed packets, trigger table
tools/bad.py
Trim rate of multi-segment receiver packets by feature of the preceding sender segment
tools/excerpt.py
Writes small sender/receiver pcaps around the first n holes
Summary
On Ubuntu's linux-gcp-7.0 kernel, on a VM with a gVNIC in the DQO queue format
and hardware GRO enabled (the default there), the receiving kernel discards
TCP payload it already holds. No counter records it. The sender repairs the
loss by retransmission, so the application receives correct data. In these
2-second runs no throughput difference was visible: affected runs moved as
many bytes as the controls (m1 4.17 GB, o1 3.96 GB, f1 3.79 GB).
The cause, from source: the gve driver hands hardware-coalesced packets to GRO
with gso_segs left at 0. When GRO holds a single segment and the next packet
of the flow is such a hardware aggregate, tcp_gro_receive() merges the
aggregate into the held segment before its flush check; the merged skb still
counts one segment, so gro_complete() skips inet_gro_complete() , the IPv4
total length keeps the single segment's value, and ip_rcv_core() trims the
skb back to it. The trim increments no MIB counter and has no drop reason.
Only this arrival order trims (see "Mechanism").
Mainline v7.0 is not affected by default: there gve advertises NETIF_F_LRO ,
off by default, and has no hardware GRO. The two commits that turn hardware
GRO on, e637c244b954 ("gve: Advertise NETIF_F_GRO_HW instead of
NETIF_F_LRO") and 3c398063ef01 ("gve: Enable hw-gro by default if device
supported"), first appear in mainline v7.1, in the same series as
ea4c1176871f ("gve: fix SW coalescing when hw-GRO is used"), which sets
gso_segs . Ubuntu's linux-gcp-7.0 took the first two with an upstream stable
patchset (from 7.0.0-1017) but not ea4c1176871f, whose message describes only
a coalescing effect and carries no Fixes: tag and no Cc: stable . Stable
6.18.55 to 6.18.68 have the same combination.
A receiver on a kernel that contains ea4c1176871f (Ubuntu 26.10,
7.3.0-1005-gcp) trims no packet in the same test, while a 7.0.0-1021-gcp
receiver in the same session does.
Kernel
Hardware GRO
gso_segs set by gve
This loss
Basis
Ubuntu linux-gcp-7.0 7.0.0-1021.23~24.04.1
on by default
no
yes
measured (this report); source: the package's diff.gz applied to mainline v7.0 leaves gve_rx_complete_rsc() without gso_segs ; changelog has e637c244b954 and 3c398063ef01, not ea4c1176871f or bda3c8381653
Ubuntu linux-gcp-7.0 7.0.0-1017, -1018 and -1019 (the changelog has no -1020)
on by default (changelog: the two patches first shipped in 7.0.0-1017.19~24.04.1; issue #103 shows rx-gro-hw on with 7.0.0-1017-gcp)
no (the fix is absent even in 7.0.0-1021)
expected, not tested
changelog, issue #103
Ubuntu 7.0.0-1014-gcp
rx-gro-hw: off [fixed] (issue #103)
no
not expected (inferred: no hardware aggregates)
issue #103
Other Ubuntu kernels on the 7.0.0-41.41 base (for example 26.04's linux-gcp)
carries e637c244b954 and 3c398063ef01 in the shared base
not checked
not checked
changelog of the shared base
Stable 6.18.55 to 6.18.68
on by default (e637c244b954 and 3c398063ef01 backported in 6.18.55)
no
expected, not tested
source only
Stable 6.18.69
on
yes (bda3c8381653 form)
not expected
source only
Mainline v7.0, linux-7.0.y up to 7.0.14 (end of life)
none; LRO advertised, off by default
no
not by default; LRO switched on by hand not examined
source
Mainline v7.1 to v7.4-rc7, stable 7.1.y, 7.2.y, 7.3.y
on
yes (ea4c1176871f)
not expected; measured on Ubuntu 7.3.0-1005-gcp
source; measured
Stable 6.12.y (6.12.123)
none; LRO
no
not by default
source
Before bda3c8381653 (v7.1 to v7.3, 7.1.y, 7.2.y, 7.3.y before 7.3.10) a packet
that rx_copybreak copied whole into the linear part still gets gso_segs 0
(source; the bda3c8381653 message says so). Whether that case can trigger the
trim was not examined.
Ubuntu's linux-gcp-7.0 does not follow linux-7.0.y: its changelog lists
upstream stable patches up to "v6.18.63, v7.3.4", so the fix is expected to
arrive with the patchsets for v6.18.69 or v7.3.10. Patchset bugs for v6.18.67
and v6.18.68 exist; none for v6.18.69 or v7.3.10 was found.
Item
Value
Zone
europe-west4-a
Sender
c3-standard-8
Receivers
c3-standard-8 and c4-standard-8
Image
ubuntu-2404-noble-amd64-v20261217 (Ubuntu 24.04.5)
Kernel
7.0.0-1021-gcp #23~24.04.1
Driver
gve 1.0.0, "DQO RDA queue format", "GVE queue format 3"
MTU
1460
Receiver offloads
rx-gro-hw: on , generic-receive-offload: on (defaults)
Rings, queues
RX/TX 1024, RX buffer 4096, 8 queues each way
TCP
cubic, timestamps on, SACK on
Control session (second session, same zone and machine type, three new VMs):
Rings, queues, MTU and the TCP sysctls are the same on both receivers.
Two plain-socket C programs, Linux kernel TCP on both ends, no dependencies
( repro/ , about 110 lines each).
sudo apt-get install -y gcc
gcc -O2 -Wall -o rsc_send rsc_send.c
gcc -O2 -Wall -o rsc_recv rsc_recv.c
# sender: start it first; it serves until Ctrl-C
# (TSO/GSO off only so that a capture on the sender shows every wire segment)
sudo ethtool -K ens3 tso off gso off
nstat -n; ./rsc_send 7000 2
# receiver, all defaults, with the sender's internal address
nstat -n; ./rsc_recv <sender-ip> 7000 4 50
# sender, after the receiver has exited and rsc_send was stopped
nstat | grep -E 'TcpRetransSegs|TCPDSACKRecvSegs'
The sender writes a byte stream with MSG_MORE , so PSH is rare. The receiver
reads and verifies every byte and sends a 32-byte request every 50 µs, so the
sender's ACK number changes inside its runs of segments.
To see the discard on the receiver during the load: sudo bpftrace trim.bt
(Ctrl-C after the load to print). This trace, not the retransmission count, is
the decisive check (see "Later sessions"). repro/README.md has the details.
The tools need Python 3 (standard library only), IPv4, and pcap files (tcpdump's default
format, not pcapng). bad.py and excerpt.py assume a 1,408-byte MSS (MTU 1460 with TCP
timestamps). Headers suffice, so capture with a small snap length. During a run:
# sender (all outgoing packets; TSO/GSO off so that the capture shows wire segments)
sudo tcpdump -i "$IF" -Q out -s 100 -B 1048576 -w snd.pcap
# receiver
sudo tcpdump -i "$IF" -Q in -s 100 -B 1048576 -w rcv.pcap tcp port 7000
Start both captures before the load and stop them (Ctrl-C) after it. A 2-second run at
about 4 GB writes about 300 MB on the sender and 20 to 100 MB on the receiver; tcpdump's
"dropped by kernel" must be 0. Copy snd.pcap to the receiver (or both to one machine),
then, from the repository root, with both pcaps there (the reproduction leaves you in
repro/ ):
python3 -I tools/hole.py snd.pcap rcv.pcap 7000 [examples]
python3 -I tools/bad.py snd.pcap rcv.pcap 7000
python3 -I tools/excerpt.py snd.pcap rcv.pcap 7000 out [n]
hole.py needed 3 GB of memory and 27 s for a 2-second run. How to read its output
( == totals , run m1):
holes 99
LOSS_holes

[truncated]

## Original Extract

gve (DQO) with rx-gro-hw on: received TCP payload silently discarded. Report and kernel-only reproducer. - macstab/gve-hwgro-data-loss

GitHub - macstab/gve-hwgro-data-loss: gve (DQO) with rx-gro-hw on: received TCP payload silently discarded. Report and kernel-only reproducer. · GitHub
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
macstab
gve-hwgro-data-loss Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
gve (DQO) with rx-gro-hw on: received TCP payload silently discarded. Report and kernel-only reproducer.
Readme MIT license Activity Custom properties Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
8 Commits 8 Commits Folders and files
evidence evidence repro repro tools tools .gitignore .gitignore LICENSE LICENSE README.md README.md View all files Repository files navigation
gve (DQO) with rx-gro-hw on: TCP payload silently discarded on the receiver
Am I affected? On the receiving VM:
IF=$(ip route show default | awk '{print $5; exit}')
ethtool -i "$IF" | grep '^driver' # driver: gve
ethtool -k "$IF" | grep rx-gro-hw # rx-gro-hw: on (not "[fixed]")
cat /proc/version_signature # Ubuntu 7.0.0-10xx.*-gcp
All three as shown, on a linux-gcp-7.0 kernel whose changelog lacks
"gve: fix SW coalescing when hw-GRO is used": affected.
Workaround: sudo ethtool -K "$IF" rx-gro-hw off (not persistent across reboots;
see "Workaround").
Reproduce: repro/README.md (two VMs, about 15 minutes, 2-second load).
Track the fix: https://bugs.launchpad.net/bugs/2193565
Read the full article: Received, then destroyed: Ubuntu's Google Cloud kernel silently cuts up to 61 KB off TCP packets it already holds
(Medium), or the shorter version on LinkedIn .
Affected: Ubuntu's linux-gcp-7.0 package (noble), measured on 7.0.0-1021-gcp,
the newest published version (7.0.0-1021.23~24.04.1; nothing newer in
-proposed). Details under "Affected kernels".
Not affected by default: mainline v7.0 and linux-7.0.y, where gve advertises
LRO, off by default, and no hardware GRO.
Fixed upstream: ea4c1176871f (v7.1) closes the path described here;
bda3c8381653 (v7.4-rc5, stable 7.3.10) completes the gso_segs fix.
Stable 6.18.69 (2026-12-19) carries ea4c1176871f, 0c7025fd24db and
bda3c8381653.
Not yet in any published or proposed linux-gcp-7.0 package. Reported to
Ubuntu as Launchpad bug #2193565:
https://bugs.launchpad.net/bugs/2193565
Write-up: the full article with the source walk-through is on Medium:
https://medium.com/@schnapka.christian/received-then-destroyed-ubuntus-google-cloud-kernel-silently-cuts-up-to-61-kb-off-tcp-packets-it-a99a6388ab9d
A shorter version is on LinkedIn:
https://www.linkedin.com/pulse/your-google-cloud-vm-received-tcp-data-kernel-threw-away-schnapka-4d95e
Related prior report: issue #103 of GoogleCloudPlatform/compute-virtual-ethernet-linux
(forwarded traffic, closed).
GoogleCloudPlatform/compute-virtual-ethernet-linux#103
This report describes a second failure path on locally delivered traffic;
see "Relation to issue #103".
Path
What it is
README.md
This report: affected kernels, all runs, evidence, mechanism, not proven
repro/rsc_send.c
Sender: serves N-second byte streams with MSG_MORE on a port until Ctrl-C
repro/rsc_recv.c
Receiver: opens C connections, verifies every byte, sends a 32-byte request every I µs
repro/trim.bt
bpftrace: gso_segs of hardware-merged packets, and what ___pskb_trim cuts, with stack
repro/README.md
Step-by-step reproduction, expected output, cleanup
evidence/trace-7.0-first-session.txt
bpftrace output of run b1 (153,860 packets with gso_segs 0, 4,160 trims)
evidence/holes-in-full.txt
Three loss holes: sender and receiver packets around each
evidence/source-7.0-receiver.txt , evidence/source-7.3-receiver.txt
Source and module checks of the 7.0 and 7.3 receivers
tools/pcap.py
Minimal pcap reader and IPv4/TCP parser used by the other tools
tools/hole.py
Matches a sender and a receiver capture: holes, loss vs reordering, trimmed packets, trigger table
tools/bad.py
Trim rate of multi-segment receiver packets by feature of the preceding sender segment
tools/excerpt.py
Writes small sender/receiver pcaps around the first n holes
Summary
On Ubuntu's linux-gcp-7.0 kernel, on a VM with a gVNIC in the DQO queue format
and hardware GRO enabled (the default there), the receiving kernel discards
TCP payload it already holds. No counter records it. The sender repairs the
loss by retransmission, so the application receives correct data. In these
2-second runs no throughput difference was visible: affected runs moved as
many bytes as the controls (m1 4.17 GB, o1 3.96 GB, f1 3.79 GB).
The cause, from source: the gve driver hands hardware-coalesced packets to GRO
with gso_segs left at 0. When GRO holds a single segment and the next packet
of the flow is such a hardware aggregate, tcp_gro_receive() merges the
aggregate into the held segment before its flush check; the merged skb still
counts one segment, so gro_complete() skips inet_gro_complete() , the IPv4
total length keeps the single segment's value, and ip_rcv_core() trims the
skb back to it. The trim increments no MIB counter and has no drop reason.
Only this arrival order trims (see "Mechanism").
Mainline v7.0 is not affected by default: there gve advertises NETIF_F_LRO ,
off by default, and has no hardware GRO. The two commits that turn hardware
GRO on, e637c244b954 ("gve: Advertise NETIF_F_GRO_HW instead of
NETIF_F_LRO") and 3c398063ef01 ("gve: Enable hw-gro by default if device
supported"), first appear in mainline v7.1, in the same series as
ea4c1176871f ("gve: fix SW coalescing when hw-GRO is used"), which sets
gso_segs . Ubuntu's linux-gcp-7.0 took the first two with an upstream stable
patchset (from 7.0.0-1017) but not ea4c1176871f, whose message describes only
a coalescing effect and carries no Fixes: tag and no Cc: stable . Stable
6.18.55 to 6.18.68 have the same combination.
A receiver on a kernel that contains ea4c1176871f (Ubuntu 26.10,
7.3.0-1005-gcp) trims no packet in the same test, while a 7.0.0-1021-gcp
receiver in the same session does.
Kernel
Hardware GRO
gso_segs set by gve
This loss
Basis
Ubuntu linux-gcp-7.0 7.0.0-1021.23~24.04.1
on by default
no
yes
measured (this report); source: the package's diff.gz applied to mainline v7.0 leaves gve_rx_complete_rsc() without gso_segs ; changelog has e637c244b954 and 3c398063ef01, not ea4c1176871f or bda3c8381653
Ubuntu linux-gcp-7.0 7.0.0-1017, -1018 and -1019 (the changelog has no -1020)
on by default (changelog: the two patches first shipped in 7.0.0-1017.19~24.04.1; issue #103 shows rx-gro-hw on with 7.0.0-1017-gcp)
no (the fix is absent even in 7.0.0-1021)
expected, not tested
changelog, issue #103
Ubuntu 7.0.0-1014-gcp
rx-gro-hw: off [fixed] (issue #103)
no
not expected (inferred: no hardware aggregates)
issue #103
Other Ubuntu kernels on the 7.0.0-41.41 base (for example 26.04's linux-gcp)
carries e637c244b954 and 3c398063ef01 in the shared base
not checked
not checked
changelog of the shared base
Stable 6.18.55 to 6.18.68
on by default (e637c244b954 and 3c398063ef01 backported in 6.18.55)
no
expected, not tested
source only
Stable 6.18.69
on
yes (bda3c8381653 form)
not expected
source only
Mainline v7.0, linux-7.0.y up to 7.0.14 (end of life)
none; LRO advertised, off by default
no
not by default; LRO switched on by hand not examined
source
Mainline v7.1 to v7.4-rc7, stable 7.1.y, 7.2.y, 7.3.y
on
yes (ea4c1176871f)
not expected; measured on Ubuntu 7.3.0-1005-gcp
source; measured
Stable 6.12.y (6.12.123)
none; LRO
no
not by default
source
Before bda3c8381653 (v7.1 to v7.3, 7.1.y, 7.2.y, 7.3.y before 7.3.10) a packet
that rx_copybreak copied whole into the linear part still gets gso_segs 0
(source; the bda3c8381653 message says so). Whether that case can trigger the
trim was not examined.
Ubuntu's linux-gcp-7.0 does not follow linux-7.0.y: its changelog lists
upstream stable patches up to "v6.18.63, v7.3.4", so the fix is expected to
arrive with the patchsets for v6.18.69 or v7.3.10. Patchset bugs for v6.18.67
and v6.18.68 exist; none for v6.18.69 or v7.3.10 was found.
Item
Value
Zone
europe-west4-a
Sender
c3-standard-8
Receivers
c3-standard-8 and c4-standard-8
Image
ubuntu-2404-noble-amd64-v20261217 (Ubuntu 24.04.5)
Kernel
7.0.0-1021-gcp #23~24.04.1
Driver
gve 1.0.0, "DQO RDA queue format", "GVE queue format 3"
MTU
1460
Receiver offloads
rx-gro-hw: on , generic-receive-offload: on (defaults)
Rings, queues
RX/TX 1024, RX buffer 4096, 8 queues each way
TCP
cubic, timestamps on, SACK on
Control session (second session, same zone and machine type, three new VMs):
Rings, queues, MTU and the TCP sysctls are the same on both receivers.
Two plain-socket C programs, Linux kernel TCP on both ends, no dependencies
( repro/ , about 110 lines each).
sudo apt-get install -y gcc
gcc -O2 -Wall -o rsc_send rsc_send.c
gcc -O2 -Wall -o rsc_recv rsc_recv.c
# sender: start it first; it serves until Ctrl-C
# (TSO/GSO off only so that a capture on the sender shows every wire segment)
sudo ethtool -K ens3 tso off gso off
nstat -n; ./rsc_send 7000 2
# receiver, all defaults, with the sender's internal address
nstat -n; ./rsc_recv <sender-ip> 7000 4 50
# sender, after the receiver has exited and rsc_send was stopped
nstat | grep -E 'TcpRetransSegs|TCPDSACKRecvSegs'
The sender writes a byte stream with MSG_MORE , so PSH is rare. The receiver
reads and verifies every byte and sends a 32-byte request every 50 µs, so the
sender's ACK number changes inside its runs of segments.
To see the discard on the receiver during the load: sudo bpftrace trim.bt
(Ctrl-C after the load to print). This trace, not the retransmission count, is
the decisive check (see "Later sessions"). repro/README.md has the details.
The tools need Python 3 (standard library only), IPv4, and pcap files (tcpdump's default
format, not pcapng). bad.py and excerpt.py assume a 1,408-byte MSS (MTU 1460 with TCP
timestamps). Headers suffice, so capture with a small snap length. During a run:
# sender (all outgoing packets; TSO/GSO off so that the capture shows wire segments)
sudo tcpdump -i "$IF" -Q out -s 100 -B 1048576 -w snd.pcap
# receiver
sudo tcpdump -i "$IF" -Q in -s 100 -B 1048576 -w rcv.pcap tcp port 7000
Start both captures before the load and stop them (Ctrl-C) after it. A 2-second run at
about 4 GB writes about 300 MB on the sender and 20 to 100 MB on the receiver; tcpdump's
"dropped by kernel" must be 0. Copy snd.pcap to the receiver (or both to one machine),
then, from the repository root, with both pcaps there (the reproduction leaves you in
repro/ ):
python3 -I tools/hole.py snd.pcap rcv.pcap 7000 [examples]
python3 -I tools/bad.py snd.pcap rcv.pcap 7000
python3 -I tools/excerpt.py snd.pcap rcv.pcap 7000 out [n]
hole.py needed 3 GB of memory and 27 s for a 2-second run. How to read its output
( == totals , run m1):
holes 99
LOSS_holes

[truncated]
