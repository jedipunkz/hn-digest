---
source: "https://github.com/jchapuis/drawing-skill"
hn_url: "https://news.ycombinator.com/item?id=50952097"
title: "Teaching Claude How to Draw"
article_title: "GitHub - jchapuis/drawing-skill: Claude draws by hand, one mark at a time, on a real tldraw canvas: measuring, blocking in, colour, ink, with each stage checked. No image model. · GitHub"
image: "https://repository-images.githubusercontent.com/1367432964/ef2d5856-6f1b-4e67-8126-b74750ca1e4a"
author: "jonaschapuis"
captured_at: "2026-12-18T14:44:11Z"
capture_tool: "hn-digest"
hn_id: 50952097
score: 1
comments: 0
posted_at: "2026-12-18T14:40:13Z"
tags:
  - hacker-news
---

# Teaching Claude How to Draw

- HN: [50952097](https://news.ycombinator.com/item?id=50952097)
- Source: [github.com](https://github.com/jchapuis/drawing-skill)
- Score: 1
- Comments: 0
- Posted: 2026-12-18T14:40:13Z

## Translation

Title: Teaching Claude How to Draw
Article title: GitHub - jchapuis/drawing-skill: Claude draws by hand, one mark at a time, on a real tldraw canvas: measuring, blocking in, colour, ink, with each stage checked. No image model. · GitHub
Description: Claude draws by hand, one mark at a time, on a real tldraw canvas: measuring, blocking in, colour, ink, with each stage checked. No image model. - jchapuis/drawing-skill

Article text:
GitHub - jchapuis/drawing-skill: Claude draws by hand, one mark at a time, on a real tldraw canvas: measuring, blocking in, colour, ink, with each stage checked. No image model. · GitHub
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
jchapuis
drawing-skill Public Notifications You must be signed in to change notification settings
Star 21 ( 21 ) You must be signed in to star a repository
Claude draws by hand, one mark at a time, on a real tldraw canvas: measuring, blocking in, colour, ink, with each stage checked. No image model.
Readme MIT license Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
41 Commits 41 Commits Folders and files
.claude-plugin .claude-plugin docs docs harness harness reference reference .gitignore .gitignore LICENSE LICENSE README.md README.md SKILL.md SKILL.md brush.py brush.py build.sh build.sh check.py check.py crop.py crop.py describe.sh describe.sh finish.py finish.py gates.sh gates.sh look.py look.py pen.py pen.py segment.py segment.py test_authored.py test_authored.py test_brush.py test_brush.py test_depth.py test_depth.py test_finish.py test_finish.py test_segment.py test_segment.py test_style.py test_style.py test_tools.py test_tools.py trace.py trace.py View all files Repository files navigation
A Claude Code skill that makes Claude draw the way a person does: one mark at
a time, from a subject in front of it.
No image model is involved. Claude writes every stroke itself, as numbers in a
Python script, and a real canvas ( tldraw ) renders it. It
works the way a drawing class teaches you to: loose lines for the pose first,
then straight lines to get the proportions right, then shapes of flat colour,
then the real outline, ink and shading. After every step it compares its render
with the subject before going on.
The result is a drawing you can open and edit, stroke by stroke, not a
generated image.
/plugin marketplace add jchapuis/drawing-skill
/plugin install drawing@drawing-skill
Or clone it into your skills folder:
git clone https://github.com/jchapuis/drawing-skill ~ /.claude/skills/drawing
Then set up the canvas once:
cd ~ /.claude/skills/drawing/harness && npm install && npm run build && npx playwright install chromium
You also need Python with numpy , scipy , pillow and opencv-python , and
the claude CLI on your PATH.
Put the picture you want drawn in an empty folder as subject.png , and ask:
You can ask for a medium and a paper too ("as watercolour and ink on cold-press
paper", "as a pencil sketch with the construction lines left in"). Claude sets
up the folder, works through the stages, and leaves you drawing.png , a
styled final.png if you asked for one, and the tldraw document behind them.
A rooster from a hand-coloured print. From left to right: the subject; an early
drawing, with the shapes right but no hatching and one even outline; the
current one, after the skill learned to measure hatching and line weight; and
that drawing finished as watercolour and ink. Subject: Randolph Caldecott,
public domain.
From a photograph: the subject, the drawing, and a coloured-pencil finish with
the construction lines left faint. Subject: David Whelan, CC0.
A portrait from a painted illustration, finished in brush pen. The cat coming
into the frame is drawn too, not dropped. Subject: "Pepper and Carrot in
traditional clothing of Bergen" by David Revoy (peppercarrot.com),
CC BY 4.0 ; cropped and redrawn.
A building from a photograph, finished as a watercolour sketch. The timber
pattern and the number of windows are counted and checked. Subject: photo by
Ralf Roletschek (Strasbourg, 2014),
CC BY 3.0 ; cropped and redrawn.
A flat vector bicycle with no outline, finished in ink pen on smooth paper.
Subject: "Flat design Race Bicycle", Openclipart, CC0.
A whole scene, drawn by several agents at once (one each for the head, body,
handlebars, bicycle, wheels and rocks), then put together and finished by one
more.
One part, a hand on a brake lever, checked magnified four times. Small parts are
always judged up close, never at the size of the whole picture.
The diagram above was drawn by the skill, mark by mark, in a test run where
the agent had only the skill and this flat source .
Even the words are lettered by hand.
Claude draws; the tools only measure
The tools can tell Claude where things are in the subject: where an edge runs,
how wide a line is, how many spokes a wheel has. They never produce a stroke.
Claude reads the measurement and types the points itself.
This is enforced. The pen refuses to save a drawing whose strokes come from a
loop, a shape function or another file, or whose points are mostly not typed
out as numbers. Auto-tracing the subject into strokes is forbidden outright,
because a traced copy can pass every check and still not be a drawing.
Stages, each checked before the next
A scene adds a planning layer on top: one centre of interest, a few big masses
of light and dark, and a table of what overlaps what. Each object is then drawn
through the stages above, in place.
The main judge is a separate Claude run that sees only the drawing, never the
subject or the script. It answers five fixed questions: what is this, what is
each figure doing, what touches what. If it says "a beetle" where the subject
shows a helmet, the drawing is wrong, whatever the numbers say. Parts are cut
out and described one by one, so a hand that reads as a paw gets caught.
Every complaint, from a judge or from Claude's own eye, is measured on both
images before any mark moves. About a quarter of a critic's complaints turn out
to be wrong.
A style.json next to the drawing picks the medium (ink pen, brush pen,
pencil, marker, watercolour and ink, gouache), how loose the hand is, the paper,
and whether to add a scanned look. The style changes how the marks are rendered,
never which marks there are. See reference/style.md .
This trades speed for fidelity. One object carried through every stage uses
roughly 350–450k tokens. A full scene split across about eight agents uses
roughly 3M.
A new kind of subject. Add reference/<subject>.md and list it in
SKILL.md 's Reference section. Give it a ```checklist block naming the
object and its pieces ( object: bike|bicycle /
sub-forms: tyre|tire rim spoke hub ... ). The build then refuses a parts
list ( parts.json ) that leaves one of those pieces out without a reason.
A new check. Add a function and a flag in check.py , with a test in
test_tools.py that passes a known-good case and fails a known-bad one.
A new instrument. Add a tool to INSTRUMENTS in pen.py .
The describer's questions are the PROMPT in describe.sh .
The canvas is a tldraw document in harness/ , driven headless by
Playwright. You can open the same document in tldraw afterwards and edit it by
hand.
SKILL.md the stages, the rules, and a map of the references
reference/ the detail: the first stage, marks, judging, style,
the full method, scenes, and one file per kind of
subject (head, figure, bird, bicycle, building, ...)
and per craft topic (line, colour, tone, light, ...)
pen.py stroke(), frame(), write(): the pen, and the check
that refuses generated marks
trace.py measures flat or printed art into regions
segment.py measures photographs and paintings into regions
crop.py, look.py crop, magnify, probe and read coordinates
check.py the checks
describe.sh the blind describer
finish.py renders the styled final picture
brush.py an optional brush renderer for the final picture
build.sh renders every stage of a drawing
gates.sh runs every check that applies, one line each
harness/ the tldraw canvas, driven from the command line
test_*.py every check tested on known-good and known-bad cases
docs/ the images in this README
Licence
Claude draws by hand, one mark at a time, on a real tldraw canvas: measuring, blocking in, colour, ink, with each stage checked. No image model.
Readme MIT license Activity Stars
1 fork Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

Claude draws by hand, one mark at a time, on a real tldraw canvas: measuring, blocking in, colour, ink, with each stage checked. No image model. - jchapuis/drawing-skill

GitHub - jchapuis/drawing-skill: Claude draws by hand, one mark at a time, on a real tldraw canvas: measuring, blocking in, colour, ink, with each stage checked. No image model. · GitHub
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
jchapuis
drawing-skill Public Notifications You must be signed in to change notification settings
Star 21 ( 21 ) You must be signed in to star a repository
Claude draws by hand, one mark at a time, on a real tldraw canvas: measuring, blocking in, colour, ink, with each stage checked. No image model.
Readme MIT license Activity Stars
1 fork Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
41 Commits 41 Commits Folders and files
.claude-plugin .claude-plugin docs docs harness harness reference reference .gitignore .gitignore LICENSE LICENSE README.md README.md SKILL.md SKILL.md brush.py brush.py build.sh build.sh check.py check.py crop.py crop.py describe.sh describe.sh finish.py finish.py gates.sh gates.sh look.py look.py pen.py pen.py segment.py segment.py test_authored.py test_authored.py test_brush.py test_brush.py test_depth.py test_depth.py test_finish.py test_finish.py test_segment.py test_segment.py test_style.py test_style.py test_tools.py test_tools.py trace.py trace.py View all files Repository files navigation
A Claude Code skill that makes Claude draw the way a person does: one mark at
a time, from a subject in front of it.
No image model is involved. Claude writes every stroke itself, as numbers in a
Python script, and a real canvas ( tldraw ) renders it. It
works the way a drawing class teaches you to: loose lines for the pose first,
then straight lines to get the proportions right, then shapes of flat colour,
then the real outline, ink and shading. After every step it compares its render
with the subject before going on.
The result is a drawing you can open and edit, stroke by stroke, not a
generated image.
/plugin marketplace add jchapuis/drawing-skill
/plugin install drawing@drawing-skill
Or clone it into your skills folder:
git clone https://github.com/jchapuis/drawing-skill ~ /.claude/skills/drawing
Then set up the canvas once:
cd ~ /.claude/skills/drawing/harness && npm install && npm run build && npx playwright install chromium
You also need Python with numpy , scipy , pillow and opencv-python , and
the claude CLI on your PATH.
Put the picture you want drawn in an empty folder as subject.png , and ask:
You can ask for a medium and a paper too ("as watercolour and ink on cold-press
paper", "as a pencil sketch with the construction lines left in"). Claude sets
up the folder, works through the stages, and leaves you drawing.png , a
styled final.png if you asked for one, and the tldraw document behind them.
A rooster from a hand-coloured print. From left to right: the subject; an early
drawing, with the shapes right but no hatching and one even outline; the
current one, after the skill learned to measure hatching and line weight; and
that drawing finished as watercolour and ink. Subject: Randolph Caldecott,
public domain.
From a photograph: the subject, the drawing, and a coloured-pencil finish with
the construction lines left faint. Subject: David Whelan, CC0.
A portrait from a painted illustration, finished in brush pen. The cat coming
into the frame is drawn too, not dropped. Subject: "Pepper and Carrot in
traditional clothing of Bergen" by David Revoy (peppercarrot.com),
CC BY 4.0 ; cropped and redrawn.
A building from a photograph, finished as a watercolour sketch. The timber
pattern and the number of windows are counted and checked. Subject: photo by
Ralf Roletschek (Strasbourg, 2014),
CC BY 3.0 ; cropped and redrawn.
A flat vector bicycle with no outline, finished in ink pen on smooth paper.
Subject: "Flat design Race Bicycle", Openclipart, CC0.
A whole scene, drawn by several agents at once (one each for the head, body,
handlebars, bicycle, wheels and rocks), then put together and finished by one
more.
One part, a hand on a brake lever, checked magnified four times. Small parts are
always judged up close, never at the size of the whole picture.
The diagram above was drawn by the skill, mark by mark, in a test run where
the agent had only the skill and this flat source .
Even the words are lettered by hand.
Claude draws; the tools only measure
The tools can tell Claude where things are in the subject: where an edge runs,
how wide a line is, how many spokes a wheel has. They never produce a stroke.
Claude reads the measurement and types the points itself.
This is enforced. The pen refuses to save a drawing whose strokes come from a
loop, a shape function or another file, or whose points are mostly not typed
out as numbers. Auto-tracing the subject into strokes is forbidden outright,
because a traced copy can pass every check and still not be a drawing.
Stages, each checked before the next
A scene adds a planning layer on top: one centre of interest, a few big masses
of light and dark, and a table of what overlaps what. Each object is then drawn
through the stages above, in place.
The main judge is a separate Claude run that sees only the drawing, never the
subject or the script. It answers five fixed questions: what is this, what is
each figure doing, what touches what. If it says "a beetle" where the subject
shows a helmet, the drawing is wrong, whatever the numbers say. Parts are cut
out and described one by one, so a hand that reads as a paw gets caught.
Every complaint, from a judge or from Claude's own eye, is measured on both
images before any mark moves. About a quarter of a critic's complaints turn out
to be wrong.
A style.json next to the drawing picks the medium (ink pen, brush pen,
pencil, marker, watercolour and ink, gouache), how loose the hand is, the paper,
and whether to add a scanned look. The style changes how the marks are rendered,
never which marks there are. See reference/style.md .
This trades speed for fidelity. One object carried through every stage uses
roughly 350–450k tokens. A full scene split across about eight agents uses
roughly 3M.
A new kind of subject. Add reference/<subject>.md and list it in
SKILL.md 's Reference section. Give it a ```checklist block naming the
object and its pieces ( object: bike|bicycle /
sub-forms: tyre|tire rim spoke hub ... ). The build then refuses a parts
list ( parts.json ) that leaves one of those pieces out without a reason.
A new check. Add a function and a flag in check.py , with a test in
test_tools.py that passes a known-good case and fails a known-bad one.
A new instrument. Add a tool to INSTRUMENTS in pen.py .
The describer's questions are the PROMPT in describe.sh .
The canvas is a tldraw document in harness/ , driven headless by
Playwright. You can open the same document in tldraw afterwards and edit it by
hand.
SKILL.md the stages, the rules, and a map of the references
reference/ the detail: the first stage, marks, judging, style,
the full method, scenes, and one file per kind of
subject (head, figure, bird, bicycle, building, ...)
and per craft topic (line, colour, tone, light, ...)
pen.py stroke(), frame(), write(): the pen, and the check
that refuses generated marks
trace.py measures flat or printed art into regions
segment.py measures photographs and paintings into regions
crop.py, look.py crop, magnify, probe and read coordinates
check.py the checks
describe.sh the blind describer
finish.py renders the styled final picture
brush.py an optional brush renderer for the final picture
build.sh renders every stage of a drawing
gates.sh runs every check that applies, one line each
harness/ the tldraw canvas, driven from the command line
test_*.py every check tested on known-good and known-bad cases
docs/ the images in this README
Licence
Claude draws by hand, one mark at a time, on a real tldraw canvas: measuring, blocking in, colour, ink, with each stage checked. No image model.
Readme MIT license Activity Stars
1 fork Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
