---
source: "https://github.com/Anharmoniclabs/APieceofthePi"
hn_url: "https://news.ycombinator.com/item?id=51135894"
title: "I used a Raspberry Pi 5's image processor to train a neural network"
article_title: "GitHub - Anharmoniclabs/APieceofthePi: paper / test · GitHub"
image: "https://opengraph.githubassets.com/53f8ca13f99f1485428dfcf4d0b0f9bf10fd90d2246960d274a92812d3c332a6/Anharmoniclabs/APieceofthePi"
author: "AnharmonicLabs"
captured_at: "2026-12-31T18:26:48Z"
capture_tool: "hn-digest"
hn_id: 51135894
score: 1
comments: 0
posted_at: "2026-12-31T17:32:32Z"
tags:
  - hacker-news
---

# I used a Raspberry Pi 5's image processor to train a neural network

- HN: [51135894](https://news.ycombinator.com/item?id=51135894)
- Source: [github.com](https://github.com/Anharmoniclabs/APieceofthePi)
- Score: 1
- Comments: 0
- Posted: 2026-12-31T17:32:32Z

## Translation

Title: I used a Raspberry Pi 5's image processor to train a neural network
Article title: GitHub - Anharmoniclabs/APieceofthePi: paper / test · GitHub
Description: paper / test . Contribute to Anharmoniclabs/APieceofthePi development by creating an account on GitHub.

Article text:
GitHub - Anharmoniclabs/APieceofthePi: paper / test · GitHub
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
Anharmoniclabs
APieceofthePi Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Readme Apache-2.0, License licenses found Cite this repository Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
2 Commits 2 Commits Folders and files
paper paper references references validation validation CHANGELOG.md CHANGELOG.md CITATION.cff CITATION.cff LICENSE LICENSE LICENSE-DATA.md LICENSE-DATA.md NOTICE NOTICE README.md README.md REPRODUCIBILITY.md REPRODUCIBILITY.md SHA256SUMS SHA256SUMS View all files Repository files navigation
Repurposing imaging circuitry for neural computation on Raspberry Pi 5 and Intel Tiger Lake
Luis M. Minier · Anharmonic Labs / Independent Researcher
Independent preprint · 31 December 2026 · Version 1.0 · No peer review
Read the paper · Annotated references · Reproducibility report · Experiment files · BibTeX
I wanted to know whether a circuit built to correct color could carry part of what a neural network learned. On a Raspberry Pi 5, resetting nine learned coefficients dropped next-character accuracy from 50.69% to 22.03%. Refitting those nine alone brought it back to 50.39%. On Intel, changing a video lookup altered 82 of 96 training histories that relied on propagated errors. All 48 local controls stayed the same. On that laptop, a trainer that reconstructed states reduced system memory traffic per update by 19.39% while increasing package energy by 12.10% relative to the original build.
Experiment
Intervention
Observed result
Raspberry Pi 5, Figure 2
Reset the nine PiSP coefficients, then refit only those coefficients.
Next-character accuracy went from 50.69% to 22.03% and back to 50.39%. The PiSP layer took longer than ARM in all 200 paired steps.
Signed maps, Figure 3
Enumerate 512 signed matrices on eight inputs and check the Pi route.
192 maps were reversible. The recorded Pi sweep recovered all 4,608 coordinates. The count has precedent in Yang et al., reference 13.
Intel Tiger Lake, Figure 4
Alter the reverse lookup and then restore it.
82 of 96 propagated histories changed. All 48 local controls held. Restoration reproduced the original bytes.
Intel training history, Figure 5
Compare reconstruction with the original stored history across six starts.
Required history storage fell 91.71% and system DRAM traffic per update fell 19.39%. Package energy rose 12.10%. All 49,766,400 checked integer coordinates matched, while eight answers changed on one seed.
Raspberry Pi 5, Figure 6
Pack query and key signs into six 32-bit words per position.
The field fell from 648 to 24 bytes. Saved nonparameter tensors decreased by 1.74%. The timing comparison used one batch.
Raspberry Pi 5, Figure 7
Restore parent map choices at fixed surrounding weights.
Composition passed 22/77 with the selected maps and 20/77 with the parent maps. Python passed 21/59 in both conditions. In a separate earlier test, uniform attention had lower loss than learned scores.
The source guide connects each page to its references. The citation map records what each source supports.
On Linux with Python 3.10 or newer, NumPy, Make and a C++17 compiler, run from the repository root.
sha256sum --check SHA256SUMS
cd validation
sha256sum --check SHA256SUMS
python3 -B validate.py
make check-words
Compare the Python output with Checks.txt . The report records the clean replay, the original ZIP checksums and how to repeat the tests. Use a fresh copy for builds.
Raspberry Pi 5, 8 GB — ARM packed the inputs and handled training. The PiSP back end applied the configured color matrix. Device runs require aarch64 Linux, compatible V4L2 PiSP nodes and headers, and the software in the Pi procedure .
Intel Core i3-1115G4, Tiger Lake UHD and VEBox — the GPU shared Y410 surfaces with VEBox. The Intel procedure requires a compatible VA-API lookup, GPU synchronization and engine counters.
Offline comparisons use saved arrays and summaries. They cannot establish device execution independently. System counters include other activity. Integer state recovery does not guarantee identical floating-point weights. Some prompts were familiar, and later model checkpoints and prompts are outside the release. Generalization and independent physical replication remain open.
GPT Astra assisted with the board inspection. OpenAI Codex assisted with code, tests, analysis and writing under my direction. Section 5 describes my role and responsibility.
I directed the probes, chose the tests and hardware and asked that we keep the failures and original models. Codex wrote and ran code under my direction, suggested controls and reconstruction, analyzed logs and helped draft the paper and figures. As sole author and steward, I take responsibility for interpretation, corrections and release.
Minier, L. (2026). A Piece of the Pi (1.0) [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.25840255
The Zenodo citation export lists Luis Minier. The paper is signed L.M. Minier. Cite the version DOI above for these results. All versions · Citation metadata · Change log
Original software is covered by Apache 2.0 . The manuscript, original figures, documentation and eligible original data are covered by CC BY 4.0 . Third-party terms remain in effect. See NOTICE .
Readme Apache-2.0, License licenses found Cite this repository Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

paper / test . Contribute to Anharmoniclabs/APieceofthePi development by creating an account on GitHub.

GitHub - Anharmoniclabs/APieceofthePi: paper / test · GitHub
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
Anharmoniclabs
APieceofthePi Public Notifications You must be signed in to change notification settings
Star 0 ( 0 ) You must be signed in to star a repository
Readme Apache-2.0, License licenses found Cite this repository Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
2 Commits 2 Commits Folders and files
paper paper references references validation validation CHANGELOG.md CHANGELOG.md CITATION.cff CITATION.cff LICENSE LICENSE LICENSE-DATA.md LICENSE-DATA.md NOTICE NOTICE README.md README.md REPRODUCIBILITY.md REPRODUCIBILITY.md SHA256SUMS SHA256SUMS View all files Repository files navigation
Repurposing imaging circuitry for neural computation on Raspberry Pi 5 and Intel Tiger Lake
Luis M. Minier · Anharmonic Labs / Independent Researcher
Independent preprint · 31 December 2026 · Version 1.0 · No peer review
Read the paper · Annotated references · Reproducibility report · Experiment files · BibTeX
I wanted to know whether a circuit built to correct color could carry part of what a neural network learned. On a Raspberry Pi 5, resetting nine learned coefficients dropped next-character accuracy from 50.69% to 22.03%. Refitting those nine alone brought it back to 50.39%. On Intel, changing a video lookup altered 82 of 96 training histories that relied on propagated errors. All 48 local controls stayed the same. On that laptop, a trainer that reconstructed states reduced system memory traffic per update by 19.39% while increasing package energy by 12.10% relative to the original build.
Experiment
Intervention
Observed result
Raspberry Pi 5, Figure 2
Reset the nine PiSP coefficients, then refit only those coefficients.
Next-character accuracy went from 50.69% to 22.03% and back to 50.39%. The PiSP layer took longer than ARM in all 200 paired steps.
Signed maps, Figure 3
Enumerate 512 signed matrices on eight inputs and check the Pi route.
192 maps were reversible. The recorded Pi sweep recovered all 4,608 coordinates. The count has precedent in Yang et al., reference 13.
Intel Tiger Lake, Figure 4
Alter the reverse lookup and then restore it.
82 of 96 propagated histories changed. All 48 local controls held. Restoration reproduced the original bytes.
Intel training history, Figure 5
Compare reconstruction with the original stored history across six starts.
Required history storage fell 91.71% and system DRAM traffic per update fell 19.39%. Package energy rose 12.10%. All 49,766,400 checked integer coordinates matched, while eight answers changed on one seed.
Raspberry Pi 5, Figure 6
Pack query and key signs into six 32-bit words per position.
The field fell from 648 to 24 bytes. Saved nonparameter tensors decreased by 1.74%. The timing comparison used one batch.
Raspberry Pi 5, Figure 7
Restore parent map choices at fixed surrounding weights.
Composition passed 22/77 with the selected maps and 20/77 with the parent maps. Python passed 21/59 in both conditions. In a separate earlier test, uniform attention had lower loss than learned scores.
The source guide connects each page to its references. The citation map records what each source supports.
On Linux with Python 3.10 or newer, NumPy, Make and a C++17 compiler, run from the repository root.
sha256sum --check SHA256SUMS
cd validation
sha256sum --check SHA256SUMS
python3 -B validate.py
make check-words
Compare the Python output with Checks.txt . The report records the clean replay, the original ZIP checksums and how to repeat the tests. Use a fresh copy for builds.
Raspberry Pi 5, 8 GB — ARM packed the inputs and handled training. The PiSP back end applied the configured color matrix. Device runs require aarch64 Linux, compatible V4L2 PiSP nodes and headers, and the software in the Pi procedure .
Intel Core i3-1115G4, Tiger Lake UHD and VEBox — the GPU shared Y410 surfaces with VEBox. The Intel procedure requires a compatible VA-API lookup, GPU synchronization and engine counters.
Offline comparisons use saved arrays and summaries. They cannot establish device execution independently. System counters include other activity. Integer state recovery does not guarantee identical floating-point weights. Some prompts were familiar, and later model checkpoints and prompts are outside the release. Generalization and independent physical replication remain open.
GPT Astra assisted with the board inspection. OpenAI Codex assisted with code, tests, analysis and writing under my direction. Section 5 describes my role and responsibility.
I directed the probes, chose the tests and hardware and asked that we keep the failures and original models. Codex wrote and ran code under my direction, suggested controls and reconstruction, analyzed logs and helped draft the paper and figures. As sole author and steward, I take responsibility for interpretation, corrections and release.
Minier, L. (2026). A Piece of the Pi (1.0) [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.25840255
The Zenodo citation export lists Luis Minier. The paper is signed L.M. Minier. Cite the version DOI above for these results. All versions · Citation metadata · Change log
Original software is covered by Apache 2.0 . The manuscript, original figures, documentation and eligible original data are covered by CC BY 4.0 . Third-party terms remain in effect. See NOTICE .
Readme Apache-2.0, License licenses found Cite this repository Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
