---
source: "https://enhancer.englyk.com/"
hn_url: "https://news.ycombinator.com/item?id=50927993"
title: "Dejpeg – AI JPEG/WebP/AVIF artifact removal, saved as lossless PNG"
article_title: "JPEG to PNG converter - remove JPEG artifacts & enhance JPEG | dejpeg"
image: "https://enhancer.englyk.com/static/img/og-cover.png"
author: "koshelevalexand"
captured_at: "2026-12-16T23:48:01Z"
capture_tool: "hn-digest"
hn_id: 50927993
score: 1
comments: 0
posted_at: "2026-12-16T23:46:02Z"
tags:
  - hacker-news
---

# Dejpeg – AI JPEG/WebP/AVIF artifact removal, saved as lossless PNG

- HN: [50927993](https://news.ycombinator.com/item?id=50927993)
- Source: [enhancer.englyk.com](https://enhancer.englyk.com/)
- Score: 1
- Comments: 0
- Posted: 2026-12-16T23:46:02Z

## Translation

Title: Dejpeg – AI JPEG/WebP/AVIF artifact removal, saved as lossless PNG
Article title: JPEG to PNG converter - remove JPEG artifacts & enhance JPEG | dejpeg
Description: dejpeg removes JPEG compression artifacts (blocking, ringing, mosquito noise) with a neural network trained per quality level, and saves the result as a lossless PNG. Runs in your browser, no sign-up.

Article text:
Skip to content
dejpeg
Converter
WebP to PNG
AVIF to PNG
Documents
How it works
Examples
Guides
API
Request API access
Converter
WebP to PNG
AVIF to PNG
Restore documents
How it works
Examples
Guides
JPEG quality checker
Tool comparison
API
Request API access
neural JPEG restoration · 20 quality-level models
JPEG to PNG converter that removes JPEG artifacts
Drop a JPEG and dejpeg erases the blocking, ringing and mosquito noise left
behind by compression, then saves the result as a lossless PNG .
No sign-up, no watermark, no second compression pass.
quality level detected automatically
full resolution kept, PNG output
Also restores WebP and
AVIF files — the same idea applied to VP8 and
AV1 damage.
JPEG, PNG or WebP up to 2 MB.
The file is used exactly as uploaded — nothing is re-compressed.
Choose an image above first — the crop inspector
appears here as soon as its preview is ready.
Drag the square over the image. On release the selected model runs
on that crop only, so you can judge the result pixel by pixel.
Choose a WebP or AVIF model from the quality list, or use the dedicated
WebP to PNG or
AVIF to PNG converter.
How JPEG artifact removal works here
A small CNN looks at the 8 × 8 block grid, the ringing around
edges and the noise floor, and reports which JPEG quality the file was saved
at — with the runner-up candidates, so you can override it.
20 restoration networks, one for every level from 5 to 100 in
5 % steps. Heavy compression and light compression damage an image
differently, so a single model always compromises on one of them.
Large images are processed in overlapping, blended tiles, so a big scan fits
in GPU memory. The result is written as PNG: converting JPEG → JPEG would add a
second layer of artifacts, PNG keeps every pixel the model recovered.
Before and after, by JPEG quality
Same source photo saved at different JPEG qualities, each cleaned by
its own model. Drag the divider.
Why a JPEG to PNG converter needs a network
The square 8 × 8 grid that shows up on
flat skies and skin tones is the first thing the models are trained to erase.
Removes ringing & mosquito noise
Ripples around text and the
coloured speckle in gradients are compression residue, not detail.
Trained on real photographs with known originals,
so it restores towards the photo instead of smearing everything.
PNG output means the cleaned image is never
compressed again — the usual failure of a plain JPEG to PNG converter.
Inference runs in overlapping tiles and blends
them, so a big scan is cleaned on a laptop GPU without running out of memory.
One HTTP request per image for cleaning whole folders,
archives or a photo pipeline.
One request, one cleaned PNG. The quality level is detected
automatically, or forced with level .
curl -F file=@photo.jpg -F level=auto \
https://enhancer.englyk.com/api/convert -o out.json
curl -F file=@photo.jpg -F level=30 -F binary=1 \
https://enhancer.englyk.com/api/convert -o photo_clean.png
With an API key
curl -F file=@photo.jpg \
-H "X-API-Key: djk_your_key_here" \
https://enhancer.englyk.com/api/convert -o photo_clean.png
# also accepted
-H "Authorization: Bearer djk_your_key_here"
?api_key=djk_... # works, but lands in access logs
Limits
A key does not buy a faster machine — it buys a
share of the one GPU that runs this. Every conversion is a few hundred
milliseconds of real compute, so budgets are set per request rather than
handed out flat.
Every response carries X-RateLimit-Limit ,
X-RateLimit-Remaining and X-RateLimit-Reset , so your
code can slow down before it gets a 429 . A wrong or revoked key is
a 401 . Read the live numbers at
/api/limits .
You only need one if 40 conversions an hour is
too few. Send the form below with the volume you actually have: one key per
project, budgeted to that volume, emailed to you as djk_… .
Keys are stored hashed, are not tied to an IP, and can be revoked the moment
they leak. Keep the key on your server — anything that can read it can
spend your budget.
Tell us what you want to clean and how much of it. The form
sends the request straight to the developer by email, and you get a reply with
limits and a key.
higher rate limits than the public endpoint
fixed quality level, or forced auto detection
self-hosted copy of the same server
JPEG throws away image detail to shrink a file. It splits the picture into
8 × 8 blocks and quantises the detail inside each one. What is
left behind is visible as square blocking along edges, ringing around text, and
mosquito noise in flat gradients. The damage is baked into the file, so
re-saving the JPEG cannot undo it — only a model that knows what the
image looked like before can guess it back.
Upload the JPEG here: dejpeg runs its restoration network on it and saves the
result as a lossless PNG. The PNG is never re-compressed, so every pixel the
model recovered survives. Re-saving a JPEG with an ordinary converter only adds
a second layer of compression damage on top of the first.
Leave it on auto . A second network reads the image and reports which
JPEG quality it was saved at, then the matching model runs. If you already know
the level — a camera setting, or a pipeline you control — pick it
by hand and that model is used directly.
Yes, that is the case it was trained for. The 8 × 8 block grid
is the strongest signal in a low quality JPEG, and the models trained at quality
5–30 remove most of it while keeping real edges. Heavily compressed faces
and very fine text stay limited by the training data, not by the format.
At quality 90–100 there is almost nothing to remove, and the matching
model changes very little — that is the correct behaviour. Enhancement
means undoing compression, not inventing detail that was never captured.
POST the file to /api/convert and the cleaned PNG comes back, with
the quality level detected automatically or forced by you. No key is needed:
40 conversions an hour, 2 MB files. A key raises
that to 200 an hour and 2 MB — send a short
note through the request form above and one is emailed to you.
It is decoded in memory on this server, kept in a small cache of the last few
uploads while you inspect it, and dropped when the cache moves on. Nothing is
stored on disk, nothing is sent anywhere else.
JPEG artifact removal, JPEG to PNG conversion and JPEG enhancement
with a network trained per quality level.
© 2026 dejpeg · built with PyTorch

## Original Extract

dejpeg removes JPEG compression artifacts (blocking, ringing, mosquito noise) with a neural network trained per quality level, and saves the result as a lossless PNG. Runs in your browser, no sign-up.

Skip to content
dejpeg
Converter
WebP to PNG
AVIF to PNG
Documents
How it works
Examples
Guides
API
Request API access
Converter
WebP to PNG
AVIF to PNG
Restore documents
How it works
Examples
Guides
JPEG quality checker
Tool comparison
API
Request API access
neural JPEG restoration · 20 quality-level models
JPEG to PNG converter that removes JPEG artifacts
Drop a JPEG and dejpeg erases the blocking, ringing and mosquito noise left
behind by compression, then saves the result as a lossless PNG .
No sign-up, no watermark, no second compression pass.
quality level detected automatically
full resolution kept, PNG output
Also restores WebP and
AVIF files — the same idea applied to VP8 and
AV1 damage.
JPEG, PNG or WebP up to 2 MB.
The file is used exactly as uploaded — nothing is re-compressed.
Choose an image above first — the crop inspector
appears here as soon as its preview is ready.
Drag the square over the image. On release the selected model runs
on that crop only, so you can judge the result pixel by pixel.
Choose a WebP or AVIF model from the quality list, or use the dedicated
WebP to PNG or
AVIF to PNG converter.
How JPEG artifact removal works here
A small CNN looks at the 8 × 8 block grid, the ringing around
edges and the noise floor, and reports which JPEG quality the file was saved
at — with the runner-up candidates, so you can override it.
20 restoration networks, one for every level from 5 to 100 in
5 % steps. Heavy compression and light compression damage an image
differently, so a single model always compromises on one of them.
Large images are processed in overlapping, blended tiles, so a big scan fits
in GPU memory. The result is written as PNG: converting JPEG → JPEG would add a
second layer of artifacts, PNG keeps every pixel the model recovered.
Before and after, by JPEG quality
Same source photo saved at different JPEG qualities, each cleaned by
its own model. Drag the divider.
Why a JPEG to PNG converter needs a network
The square 8 × 8 grid that shows up on
flat skies and skin tones is the first thing the models are trained to erase.
Removes ringing & mosquito noise
Ripples around text and the
coloured speckle in gradients are compression residue, not detail.
Trained on real photographs with known originals,
so it restores towards the photo instead of smearing everything.
PNG output means the cleaned image is never
compressed again — the usual failure of a plain JPEG to PNG converter.
Inference runs in overlapping tiles and blends
them, so a big scan is cleaned on a laptop GPU without running out of memory.
One HTTP request per image for cleaning whole folders,
archives or a photo pipeline.
One request, one cleaned PNG. The quality level is detected
automatically, or forced with level .
curl -F file=@photo.jpg -F level=auto \
https://enhancer.englyk.com/api/convert -o out.json
curl -F file=@photo.jpg -F level=30 -F binary=1 \
https://enhancer.englyk.com/api/convert -o photo_clean.png
With an API key
curl -F file=@photo.jpg \
-H "X-API-Key: djk_your_key_here" \
https://enhancer.englyk.com/api/convert -o photo_clean.png
# also accepted
-H "Authorization: Bearer djk_your_key_here"
?api_key=djk_... # works, but lands in access logs
Limits
A key does not buy a faster machine — it buys a
share of the one GPU that runs this. Every conversion is a few hundred
milliseconds of real compute, so budgets are set per request rather than
handed out flat.
Every response carries X-RateLimit-Limit ,
X-RateLimit-Remaining and X-RateLimit-Reset , so your
code can slow down before it gets a 429 . A wrong or revoked key is
a 401 . Read the live numbers at
/api/limits .
You only need one if 40 conversions an hour is
too few. Send the form below with the volume you actually have: one key per
project, budgeted to that volume, emailed to you as djk_… .
Keys are stored hashed, are not tied to an IP, and can be revoked the moment
they leak. Keep the key on your server — anything that can read it can
spend your budget.
Tell us what you want to clean and how much of it. The form
sends the request straight to the developer by email, and you get a reply with
limits and a key.
higher rate limits than the public endpoint
fixed quality level, or forced auto detection
self-hosted copy of the same server
JPEG throws away image detail to shrink a file. It splits the picture into
8 × 8 blocks and quantises the detail inside each one. What is
left behind is visible as square blocking along edges, ringing around text, and
mosquito noise in flat gradients. The damage is baked into the file, so
re-saving the JPEG cannot undo it — only a model that knows what the
image looked like before can guess it back.
Upload the JPEG here: dejpeg runs its restoration network on it and saves the
result as a lossless PNG. The PNG is never re-compressed, so every pixel the
model recovered survives. Re-saving a JPEG with an ordinary converter only adds
a second layer of compression damage on top of the first.
Leave it on auto . A second network reads the image and reports which
JPEG quality it was saved at, then the matching model runs. If you already know
the level — a camera setting, or a pipeline you control — pick it
by hand and that model is used directly.
Yes, that is the case it was trained for. The 8 × 8 block grid
is the strongest signal in a low quality JPEG, and the models trained at quality
5–30 remove most of it while keeping real edges. Heavily compressed faces
and very fine text stay limited by the training data, not by the format.
At quality 90–100 there is almost nothing to remove, and the matching
model changes very little — that is the correct behaviour. Enhancement
means undoing compression, not inventing detail that was never captured.
POST the file to /api/convert and the cleaned PNG comes back, with
the quality level detected automatically or forced by you. No key is needed:
40 conversions an hour, 2 MB files. A key raises
that to 200 an hour and 2 MB — send a short
note through the request form above and one is emailed to you.
It is decoded in memory on this server, kept in a small cache of the last few
uploads while you inspect it, and dropped when the cache moves on. Nothing is
stored on disk, nothing is sent anywhere else.
JPEG artifact removal, JPEG to PNG conversion and JPEG enhancement
with a network trained per quality level.
© 2026 dejpeg · built with PyTorch
