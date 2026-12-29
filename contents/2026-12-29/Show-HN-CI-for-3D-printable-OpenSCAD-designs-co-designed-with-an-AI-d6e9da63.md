---
source: "https://github.com/shaiss/print-bench"
hn_url: "https://news.ycombinator.com/item?id=51107465"
title: "Show HN: CI for 3D-printable OpenSCAD designs, co-designed with an AI"
article_title: "GitHub - shaiss/print-bench: Parametric 3D-printable designs, gated before they ship. · GitHub"
image: "https://repository-images.githubusercontent.com/1318795633/7202c528-558c-42e7-b660-f852ad75ae0b"
author: "shaiss"
captured_at: "2026-12-29T18:32:57Z"
capture_tool: "hn-digest"
hn_id: 51107465
score: 1
comments: 0
posted_at: "2026-12-29T18:05:41Z"
tags:
  - hacker-news
---

# Show HN: CI for 3D-printable OpenSCAD designs, co-designed with an AI

- HN: [51107465](https://news.ycombinator.com/item?id=51107465)
- Source: [github.com](https://github.com/shaiss/print-bench)
- Score: 1
- Comments: 0
- Posted: 2026-12-29T18:05:41Z

## Translation

Title: Show HN: CI for 3D-printable OpenSCAD designs, co-designed with an AI
Article title: GitHub - shaiss/print-bench: Parametric 3D-printable designs, gated before they ship. · GitHub
Description: Parametric 3D-printable designs, gated before they ship. - shaiss/print-bench

Article text:
GitHub - shaiss/print-bench: Parametric 3D-printable designs, gated before they ship. · GitHub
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
shaiss
print-bench Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Parametric 3D-printable designs, gated before they ship.
Readme CC-BY-SA-4.0 license Contributing
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
942 Commits 942 Commits Folders and files
.claude .claude .github .github audits audits designs designs docs docs growth growth lib lib people people scripts scripts site site styles styles telemetry telemetry templates templates tools tools .gitignore .gitignore .gitleaks.toml .gitleaks.toml .gitleaksignore .gitleaksignore CLAUDE.md CLAUDE.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE NOTICE NOTICE PM.md PM.md README.md README.md printer.conf printer.conf vercel.json vercel.json View all files Repository files navigation
Co-designed, review-hardened, printable: parametric 3D-printing designs
written in OpenSCAD , iterated with an AI
co-designer, and gated by automated printability checks before they ship.
Live site → printbench.xyz — browse every design, style and product page.
Try it in your browser — the live site's 3D viewer renders this design's own OpenSCAD source at its default settings, on your machine. Nothing is uploaded.
Star the repo · Contribute · Live catalog · License · NOTICE
AI agents write the code and the designs in this repository. The backlog burn takes one opted-in platform issue and opens a draft pull request through /ship-issue ; the design run takes one design brief through the co-design loop and opens a draft pull request once the printability gates pass. On a design pull request, the AI reviewers Jane (printability) and Drik (fitness-for-purpose) post tagged findings and the design's PM triages each one; on an autonomy pull request, the Oracle posts one advisory review. CI checks the geometry — a render, a printability check, and a PrusaSlicer test-slice — and regenerates derived previews itself. The human lead approves every merge, and a run that hits a question only a human should answer parks the issue and stops.
Design
nuggs — An 80 mm-bore tunnel system for an adult Syrian hamster, built around one genderless quarter-turn port that every module carries at every end. The kit that exists today is the Bin Bridge: two bulkheads and one straight joining two enclosures through their walls, with nothing inside the cage.
nuggs-bottle-adapter — The NUGGS bottle adapter (issue #515): the part that turns an off-the-shelf PCO-1881 water bottle into a drop-in habitat module. One printed body, two interfaces — the standard genderless quarter-turn NUGGS port below (80 mm bore, full library defaults), a threaded throat above that takes a stock bottle finish. The animal never passes through this module: the passage narrows to the bottle's own orifice by design, so this is a service module (water/bedding), not a transit module — the 70 mm bore floor governs entrances an animal uses, and the port below it stays full standard.
nuggs-den — A terminal NUGGS module — the first one in the system that is not a run of bore. nuggs is the straight (the Bin Bridge), and the nuggs backlog lists elbow / node / open module / wye, all of them still tube; nuggs-yard shares the nuggs- name but not the port, so it is a sibling, not a system module. This is the end-cap: a single-port rounded refuge bulb that turns the dead flat wall at the end of a run into a place to sit, hoard and hide.
nuggs-elbow — A first-party NUGGS module: a curved (elbow) tube that routes an 80 mm-bore run around a corner, carrying the genderless quarter-turn NUGGS port ( nuggs_neck() / nuggs_port() from lib/nuggs-coupling.scad ) on each end, joined by a bent tube shell with a continuous, smooth bore through the bend (welfare non-negotiable). It is a consumer of the port standard, exactly like designs/nuggs : it builds one cfg with nuggs_cfg() defaults and never redefines a coupling number.
nuggs-frieda — A Word-World module: a NUGGS straight whose midspan is made of the resident's name — FRIEDA wrapped around the tube as a structural
[truncated]
Design
bistable-toggle — A fixed–fixed pre-buckled arch with two stable states (bowed up / bowed down) separated by a negative-stiffness region: power only to switch, not to hold. The monostable snap of snap-cantilever-clip taken to genuine bistability.
compliant-gripper — A monolithic print-in-place parallel-jaw gripper. Each jaw rides a parallelogram of two leaf flexures, so the grip faces stay mutually parallel while they translate in Y. A captive push-plunger drives both jaws through diagonal edge-notches; a pre-buckled arch (the #389 solve) drops its apex tip into a valley detent on the plunger wing and holds the clamped state with zero applied force. Push the tab → jaws close in parallel → tip passes the crest and seats in the valley → held. Pull the tab → tip climbs back over the crest → flexures spring the jaws open. One piece, no supports, no assembly.
constant-force-slider — A linear shuttle that moves under ~constant force over its stroke. It rides a guide slot (print-in-place sliding fit) and is returned by a QZS spring built from two flexure families in parallel.
cross-axis-flexure-pivot — A desk-scale, monolithic, support-free hinge that rotates about a near-fixed virtual center : two slender beams cross at mid-span and weld at the crossing, so the stage's rotation center stays put under light load — the property a single small-length flexural pivot (SLFP) lacks. A finger tab twists the stage ±40° between hard stops; over-twist bottoms out on plastic, not on the beams. The brief's demo physics: PRBM crossed-beam kinematics (virtual center), FDM fatigue orientation (layers parallel to flex), and the compression weakness as a deliberate, invited demo — not a surprise failure.
czs-slider — A one-piece captive slider whose resistive force is near-constant across its stroke — push the knob and it glides at ~2 N instead of fighting a rising spring — printed in place, support-free, in PETG.
let-folding-panel — Two rigid panels joined by a Lamina-Emergent Tors
[truncated]
Every design here prints without slicer supports — leave them off.
These parts come off the bed ready to move — free each one as its card says, and keep auto-supports off.
Design
alcove-rod-socket — A parametric, two-part screw-together end socket for a 40 mm round curtain/closet rod spanning a recess or alcove, used in pairs: a wall boss screwed flat to each facing wall, the rod's ends plugging into knurled collars that hand-thread onto the bosses. Removing the rod for washing = unthread the collar, no tools. Brief: issue #355 (reworked from MakerWorld #1200171, a 2-part fixed-STL 25 mm holder, scaled intent not mesh).
battery-caddy — A one-piece wall-mounted AA/AAA cell caddy (brief: issue #704). Vertical lanes store a gravity-fed column of cells; the bottom cell of each lane is pinched by printed compliant spring blades and pulls out one-handed against a tunable release force. 4 × AA + 4 × AAA on a spine, 2 × M4 wall screws. Style: workshop-utility .
calibration-cube — Simple dimensional-accuracy test print; also serves as the repo's starter design demonstrating the parameter conventions.
desiccant-capsule — Refillable two-part capsule for loose silica gel beads, lived-in filament dry-boxes. Perforated body lets air/moisture reach the beads; screw-on lid with real threads (not press-fit) and a ribbed grip edge so it can be opened with dry-box gloves on. Must print on FDM with no supports on either part.
extrusion-shelf-bracket — A shelf corner bracket that locks into the side slot of standard 2020 T-slot aluminum extrusion : hammer-head lugs on the back of the plate slide along the slot, so a shelf board attaches anywhere along a rail with no T-nuts and no frame teardown. Horizontal arm carries the board between 45° gussets and a front stop lip. One printable part + a fit coupon. Brief: issue #283 (design-brief, workshop-utility style).
extrusion-spool-holder — A filament-spool peg for standard 2020 T-slot extrusion: slide it into a side slot from an open rail end and it cantilevers a horizontal axle stub that a 1 kg spool (bore Ø52) drops onto and spins on its own bore — zero hardware, zero bearings. Brief: issue #669. Style: work
[truncated]
Open the design's folder above — its README.md is the product page:
what it is, print settings, and the parameters worth tuning for your
printer. NOTES.md holds the engineering log and measurements.
./scripts/render.sh < name > # produces build/<name>.stl and build/<name>.png
Slice build/<name>.stl with the settings from the product page. If the
design ships a <name>-coupon.scad , print that first — it's a short
test print for dialing in the fit parameters before you commit to the
full part.
All dimensions are in millimeters. Designs target FDM printing by default
and expose printer-tuning parameters (wall thickness, fit tolerances) at
the top of each file. To tune a fit without editing files:
./scripts/render.sh < name > --sweep thread_tol=0.15:0.35:0.05
renders one labeled strip of test coupons across the range instead of five
sequential guess-prints.
Want it to look a certain way?
Point the toolchain at a model whose look you like and it writes down why
it looks that way — the radius reused on its edges, chamfer or fillet, how
smooth its curves are, what size holes it drills — as a style you can build
new designs to and check them against:
./scripts/style-lift.sh < name > < reference.stl > --source < url > --license < terms >
./scripts/style-check.sh < name > # does a part actually belong to the family?
Styles live in styles/ ; pick one from the catalog there and a
design can include <styles/<name>/style.scad> to build from its numbers
directly. See stylelift for how the measuring
works, and the /style-spec skill for lifting a new one.
Keep a design's tray and put your own lid on it. In OpenSCAD that is one
include of the original plus a redefinition of the parts you want
different — the original's own code then calls your version — so a remix
here is a design directory of its own that stays tied to what it was built
from, not a copy that quietly stops tracking it.
Two things the repo adds to that. Each remix records its parents in a
derives.conf , so changing an original automatically re-checks everything
built on it. And every replacement it claims to make is proved against the
original's own export before it can ship: OpenSCAD says nothing at all when
a redefinition misses — misspell the part name and you get a flawless,
watertight print of the part you were trying to replace — so the

[truncated]

## Original Extract

Parametric 3D-printable designs, gated before they ship. - shaiss/print-bench

GitHub - shaiss/print-bench: Parametric 3D-printable designs, gated before they ship. · GitHub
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
shaiss
print-bench Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
Parametric 3D-printable designs, gated before they ship.
Readme CC-BY-SA-4.0 license Contributing
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
942 Commits 942 Commits Folders and files
.claude .claude .github .github audits audits designs designs docs docs growth growth lib lib people people scripts scripts site site styles styles telemetry telemetry templates templates tools tools .gitignore .gitignore .gitleaks.toml .gitleaks.toml .gitleaksignore .gitleaksignore CLAUDE.md CLAUDE.md CONTRIBUTING.md CONTRIBUTING.md LICENSE LICENSE NOTICE NOTICE PM.md PM.md README.md README.md printer.conf printer.conf vercel.json vercel.json View all files Repository files navigation
Co-designed, review-hardened, printable: parametric 3D-printing designs
written in OpenSCAD , iterated with an AI
co-designer, and gated by automated printability checks before they ship.
Live site → printbench.xyz — browse every design, style and product page.
Try it in your browser — the live site's 3D viewer renders this design's own OpenSCAD source at its default settings, on your machine. Nothing is uploaded.
Star the repo · Contribute · Live catalog · License · NOTICE
AI agents write the code and the designs in this repository. The backlog burn takes one opted-in platform issue and opens a draft pull request through /ship-issue ; the design run takes one design brief through the co-design loop and opens a draft pull request once the printability gates pass. On a design pull request, the AI reviewers Jane (printability) and Drik (fitness-for-purpose) post tagged findings and the design's PM triages each one; on an autonomy pull request, the Oracle posts one advisory review. CI checks the geometry — a render, a printability check, and a PrusaSlicer test-slice — and regenerates derived previews itself. The human lead approves every merge, and a run that hits a question only a human should answer parks the issue and stops.
Design
nuggs — An 80 mm-bore tunnel system for an adult Syrian hamster, built around one genderless quarter-turn port that every module carries at every end. The kit that exists today is the Bin Bridge: two bulkheads and one straight joining two enclosures through their walls, with nothing inside the cage.
nuggs-bottle-adapter — The NUGGS bottle adapter (issue #515): the part that turns an off-the-shelf PCO-1881 water bottle into a drop-in habitat module. One printed body, two interfaces — the standard genderless quarter-turn NUGGS port below (80 mm bore, full library defaults), a threaded throat above that takes a stock bottle finish. The animal never passes through this module: the passage narrows to the bottle's own orifice by design, so this is a service module (water/bedding), not a transit module — the 70 mm bore floor governs entrances an animal uses, and the port below it stays full standard.
nuggs-den — A terminal NUGGS module — the first one in the system that is not a run of bore. nuggs is the straight (the Bin Bridge), and the nuggs backlog lists elbow / node / open module / wye, all of them still tube; nuggs-yard shares the nuggs- name but not the port, so it is a sibling, not a system module. This is the end-cap: a single-port rounded refuge bulb that turns the dead flat wall at the end of a run into a place to sit, hoard and hide.
nuggs-elbow — A first-party NUGGS module: a curved (elbow) tube that routes an 80 mm-bore run around a corner, carrying the genderless quarter-turn NUGGS port ( nuggs_neck() / nuggs_port() from lib/nuggs-coupling.scad ) on each end, joined by a bent tube shell with a continuous, smooth bore through the bend (welfare non-negotiable). It is a consumer of the port standard, exactly like designs/nuggs : it builds one cfg with nuggs_cfg() defaults and never redefines a coupling number.
nuggs-frieda — A Word-World module: a NUGGS straight whose midspan is made of the resident's name — FRIEDA wrapped around the tube as a structural
[truncated]
Design
bistable-toggle — A fixed–fixed pre-buckled arch with two stable states (bowed up / bowed down) separated by a negative-stiffness region: power only to switch, not to hold. The monostable snap of snap-cantilever-clip taken to genuine bistability.
compliant-gripper — A monolithic print-in-place parallel-jaw gripper. Each jaw rides a parallelogram of two leaf flexures, so the grip faces stay mutually parallel while they translate in Y. A captive push-plunger drives both jaws through diagonal edge-notches; a pre-buckled arch (the #389 solve) drops its apex tip into a valley detent on the plunger wing and holds the clamped state with zero applied force. Push the tab → jaws close in parallel → tip passes the crest and seats in the valley → held. Pull the tab → tip climbs back over the crest → flexures spring the jaws open. One piece, no supports, no assembly.
constant-force-slider — A linear shuttle that moves under ~constant force over its stroke. It rides a guide slot (print-in-place sliding fit) and is returned by a QZS spring built from two flexure families in parallel.
cross-axis-flexure-pivot — A desk-scale, monolithic, support-free hinge that rotates about a near-fixed virtual center : two slender beams cross at mid-span and weld at the crossing, so the stage's rotation center stays put under light load — the property a single small-length flexural pivot (SLFP) lacks. A finger tab twists the stage ±40° between hard stops; over-twist bottoms out on plastic, not on the beams. The brief's demo physics: PRBM crossed-beam kinematics (virtual center), FDM fatigue orientation (layers parallel to flex), and the compression weakness as a deliberate, invited demo — not a surprise failure.
czs-slider — A one-piece captive slider whose resistive force is near-constant across its stroke — push the knob and it glides at ~2 N instead of fighting a rising spring — printed in place, support-free, in PETG.
let-folding-panel — Two rigid panels joined by a Lamina-Emergent Tors
[truncated]
Every design here prints without slicer supports — leave them off.
These parts come off the bed ready to move — free each one as its card says, and keep auto-supports off.
Design
alcove-rod-socket — A parametric, two-part screw-together end socket for a 40 mm round curtain/closet rod spanning a recess or alcove, used in pairs: a wall boss screwed flat to each facing wall, the rod's ends plugging into knurled collars that hand-thread onto the bosses. Removing the rod for washing = unthread the collar, no tools. Brief: issue #355 (reworked from MakerWorld #1200171, a 2-part fixed-STL 25 mm holder, scaled intent not mesh).
battery-caddy — A one-piece wall-mounted AA/AAA cell caddy (brief: issue #704). Vertical lanes store a gravity-fed column of cells; the bottom cell of each lane is pinched by printed compliant spring blades and pulls out one-handed against a tunable release force. 4 × AA + 4 × AAA on a spine, 2 × M4 wall screws. Style: workshop-utility .
calibration-cube — Simple dimensional-accuracy test print; also serves as the repo's starter design demonstrating the parameter conventions.
desiccant-capsule — Refillable two-part capsule for loose silica gel beads, lived-in filament dry-boxes. Perforated body lets air/moisture reach the beads; screw-on lid with real threads (not press-fit) and a ribbed grip edge so it can be opened with dry-box gloves on. Must print on FDM with no supports on either part.
extrusion-shelf-bracket — A shelf corner bracket that locks into the side slot of standard 2020 T-slot aluminum extrusion : hammer-head lugs on the back of the plate slide along the slot, so a shelf board attaches anywhere along a rail with no T-nuts and no frame teardown. Horizontal arm carries the board between 45° gussets and a front stop lip. One printable part + a fit coupon. Brief: issue #283 (design-brief, workshop-utility style).
extrusion-spool-holder — A filament-spool peg for standard 2020 T-slot extrusion: slide it into a side slot from an open rail end and it cantilevers a horizontal axle stub that a 1 kg spool (bore Ø52) drops onto and spins on its own bore — zero hardware, zero bearings. Brief: issue #669. Style: work
[truncated]
Open the design's folder above — its README.md is the product page:
what it is, print settings, and the parameters worth tuning for your
printer. NOTES.md holds the engineering log and measurements.
./scripts/render.sh < name > # produces build/<name>.stl and build/<name>.png
Slice build/<name>.stl with the settings from the product page. If the
design ships a <name>-coupon.scad , print that first — it's a short
test print for dialing in the fit parameters before you commit to the
full part.
All dimensions are in millimeters. Designs target FDM printing by default
and expose printer-tuning parameters (wall thickness, fit tolerances) at
the top of each file. To tune a fit without editing files:
./scripts/render.sh < name > --sweep thread_tol=0.15:0.35:0.05
renders one labeled strip of test coupons across the range instead of five
sequential guess-prints.
Want it to look a certain way?
Point the toolchain at a model whose look you like and it writes down why
it looks that way — the radius reused on its edges, chamfer or fillet, how
smooth its curves are, what size holes it drills — as a style you can build
new designs to and check them against:
./scripts/style-lift.sh < name > < reference.stl > --source < url > --license < terms >
./scripts/style-check.sh < name > # does a part actually belong to the family?
Styles live in styles/ ; pick one from the catalog there and a
design can include <styles/<name>/style.scad> to build from its numbers
directly. See stylelift for how the measuring
works, and the /style-spec skill for lifting a new one.
Keep a design's tray and put your own lid on it. In OpenSCAD that is one
include of the original plus a redefinition of the parts you want
different — the original's own code then calls your version — so a remix
here is a design directory of its own that stays tied to what it was built
from, not a copy that quietly stops tracking it.
Two things the repo adds to that. Each remix records its parents in a
derives.conf , so changing an original automatically re-checks everything
built on it. And every replacement it claims to make is proved against the
original's own export before it can ship: OpenSCAD says nothing at all when
a redefinition misses — misspell the part name and you get a flawless,
watertight print of the part you were trying to replace — so the

[truncated]
