---
source: "https://eitherway.io/posts/llm-engine-comparison/"
hn_url: "https://news.ycombinator.com/item?id=51130729"
title: "Comparison of Local LLM Engines: Same Model, Same M4 Pro, 3x Faster"
article_title: "Comparison of Local LLM Engines: Same Model, Same M4 Pro, 3x Faster | eitherway"
image: "https://eitherway.io/img/posts/llm-engine-comparison/llm-engine-comparison-preview.png"
author: "eitherway"
captured_at: "2026-12-31T10:16:11Z"
capture_tool: "hn-digest"
hn_id: 51130729
score: 1
comments: 0
posted_at: "2026-12-31T10:06:34Z"
tags:
  - hacker-news
---

# Comparison of Local LLM Engines: Same Model, Same M4 Pro, 3x Faster

- HN: [51130729](https://news.ycombinator.com/item?id=51130729)
- Source: [eitherway.io](https://eitherway.io/posts/llm-engine-comparison/)
- Score: 1
- Comments: 0
- Posted: 2026-12-31T10:06:34Z

## Translation

Title: Comparison of Local LLM Engines: Same Model, Same M4 Pro, 3x Faster
Article title: Comparison of Local LLM Engines: Same Model, Same M4 Pro, 3x Faster | eitherway
Description: A comparison of three local LLM inference apps and engines: MLX, llama.cpp and Splash. Tested on a MacBook Pro M4 Pro with real-world scenarios.

Article text:
Via, the one-eyed monster of eitherway
Comparison of Local LLM Engines: Same Model , Same M4 Pro, 3x Faster
The wild jungle of local LLM engines Quick intro into model variant descriptions / abbreviations
Two years ago I tried out local LLMs for the first time. Back then they were slow and error-prone, but recently I saw more and more impressive demos of local LLMs (see this demo of Muse Glimmer 1.5 from ariwilson on HackerNews ). So I thought I might give it another shot.
The problem is: How? Should I use Ollama? Splash? Unsloth? oMLX? LM Studio? What is faster?
To my surprise I couldn’t find a post on HackerNews, where there is a direct comparison of the latest and greatest local LLM engines/apps.
And it turns out, the difference between tools can be pretty big: It decides if you wait 3 or 11 minutes for the result of your prompt.
The wild jungle of local LLM engines
First off, there are about a dozen apps to run local LLMs, but as far as I could find, there are only three engine families running underneath them:
mlx-lm A library from Apple that runs the inference with MLX (also Apple’s framework) underneath.
llama.cpp Started by Georgi Gerganov to run Facebook’s LLaMA models. Runs a framework called ggml underneath.
splash Very specialized engine. Claims to be very speedy, because of the use of speculative decoding and “specialized metal kernels”. Only supports some models.
Different apps use different frameworks to run the models:
Ollama the app that I used two years ago for testing
external models can be run through it, but it’s not a default choice
recognizes models from the Hugging Face hub by default
recognizes models from the Hugging Face hub by default
Quick intro into model variant descriptions / abbreviations
Quantization : Roughly how many bits does each model weight have? For local inference on my machine 4-bit or 6-bit is typical, but that depends on many factors. Fewer bits means less quality, but usually also faster speed. So Q4 , Q6 , Q8 means roughly the bits per weight.
Names like UD-Q4_K_XL or oQ4e are dynamic quantization sizes. Meaning some layers get more bits per weight and others get fewer.
Format : llama.cpp and Splash read GGUF files, MLX needs, well, the MLX format. That’s why I couldn’t use the same model variant in all tests. It basically determines how the weights are structured and saved.
Speculative decoding : a small “assistant model” is run, which generates more than one token in a go and the big model checks them. If the tokens are correct, they are kept. DFlash2 is a method for doing this. It’s built by Inco, the same company that developed Splash.
Size : 30B means 30 billion parameters / weights.
One of the important things when playing around with local models is speed: I want a good result, but I also want it as fast as possible. So I will measure if we get any speed gain from using one or the other inference engine.
I will compare those LLM engines: MLX through oMLX & Ollama, llama.cpp through Unsloth, Splash through oMLX.
The demos and feedback for Muse Glimmer 1.5 seemed very positive, so we try this as our model. It’s also a relatively big model that still fits in my RAM.
As I’m not designing a benchmark here, I’m testing this from an end user perspective.
I will use three real world prompts for evaluation:
Local Analysis of fitness data. I recently got a power meter for my bike and I wanted an analysis of what I could do better on my next ride. Show full prompt Analyze the Garmin activity file at ./ride.fit. It is a short, easy bike ride and my first one with a power meter. I'm a [type] endurance athlete and weigh [weight]. I'm [age] years old. Currently, [hours] training hours per week and I'm [sex].
1. Calculate my best average power over 1, 5 and 20 minutes, in watts and W/kg.
2. Compare these values with typical ranges for hobby cyclists. Take into account that this was an easy ride, not an all-out effort, and say what the data can and cannot tell about my fitness.
3. Give me the three most useful things to do differently on my next ride, each backed by a number from the file.
Write me the report as report.html
Finding a forgotten HackerNews Post. Firefox’s history UI makes it notoriously difficult to find pages you visited, especially if you know only related information. Show full prompt I want to query my local firefox history db. I opened this url `https://claude.ai/artifact/R2bfZSU7r7rdPU54cqsSZx` after reading a HackerNews `https://news.ycombinator.com/` comment section. I have since opened the claude url again. Please give me the relevant comment section based on the ./places.sqlite file.
Building a cute little dancing robot. Show full prompt Build a 3D dancing robot as a single HTML file I can open in my browser. You can load Three.js from a CDN. The robot should be cute and hang from a wall. It should be an arm with 5 servo joints: a rotating base, a shoulder pitch, an elbow pitch, a neck pitch and a head roll. There should be a slider to adjust the speed of the animation from 1x-3x. Output it as robot.html and don't test it.
Those are prompts that you probably want a local LLM to handle and not a cloud inference provider.
As this is a real world scenario I will also use my agent harness of choice Pi .
I built a custom Pi extension, which lets me evaluate a single shot prompt based on the following metrics:
Decode speed Decode is the actual writing of output tokens (including reasoning tokens).
Prefill speed Prefill is reading and parsing the prompt.
What I took care of before testing each scenario:
Cleared cache before running each prompt, so that a cached prompt will not lead to different results.
Let the MacBook cool down before any new prompt
MacBook was fully charged and plugged into power the whole time.
At a given time only Ghostty with pi, a text editor with this blog article and the LLM engine was running.
Because of this setup, there are several shortcomings:
An engine may perform better on another model than Muse Glimmer 1.5
An engine may perform better on different prompts.
This is only tested on my MacBook, I have no data for other hardware.
Each prompt ran only once. So there is not enough data for a median or something similar, but I need my MacBook back.
The comparison gets tested on a MacBook Pro 14" with an M4 Pro and 48 GB of unified memory .
I will use Muse Glimmer 1.5 30B, medium reasoning, 64k context configured in pi .
I will run every engine with a model of “Muse Glimmer 1.5”. Ollama by default only gives you one model option, so I chose the official one. MLX needs by default a different model, because it needs, well, the MLX format.
Speed (fitness / firefox / robot)
Speculative decoding (fitness / firefox / robot)
Calculated from the engine logs.
Quality-wise, the results all seemed very comparable. I couldn’t really detect a fault or big mistake anywhere.
Based on those 3 runs (4 if you count one failed run, because the context window was too small), I calculated a time adjusted to the output tokens. I did this because all runs are the same model and I suspect a higher output token usage was just because of a few bad tokens and bad luck. This is a hypothesis. However, it doesn’t change which combination was the fastest in all 3 runs.
token_adjusted_time = (average input tokens of all four / prefill speed) + (average output tokens of all 4 / decode speed)
Token-adjusted time Show data Engine Fitness Firefox Robot oMLX + Splash 8:10 2:45 3:08 Ollama 13:39 5:46 4:29 Unsloth 17:57 7:20 7:16 oMLX + MLX 22:00 8:34 9:51 As you can see Splash stomps the competition in every discipline. It had a higher decode token speed in every discipline, and it also notably had a way faster prefill speed.
I suspect oMLX + MLX will run much faster, if I also turn on speculative decoding, which is turned off by default. I will test that, but not now, because this post frankly cost too much time already. I would also love to try raw Splash instead of going through oMLX.
oMLX seems to be the most interesting option, especially because GGUF models can be served with Splash. Their promise of 2-3x faster speed really seems to hold up. What I also like is that oMLX also searches the Hugging Face directories for models. Both DFlash2 and Splash seem very promising, both developed by Inco.
Either way, see you next time.
This post was written by a human, but proofread by Claude for syntax, grammar and logical errors.
Back to Homepage eitherway – the blog with the one-eyed monster

## Original Extract

A comparison of three local LLM inference apps and engines: MLX, llama.cpp and Splash. Tested on a MacBook Pro M4 Pro with real-world scenarios.

Via, the one-eyed monster of eitherway
Comparison of Local LLM Engines: Same Model , Same M4 Pro, 3x Faster
The wild jungle of local LLM engines Quick intro into model variant descriptions / abbreviations
Two years ago I tried out local LLMs for the first time. Back then they were slow and error-prone, but recently I saw more and more impressive demos of local LLMs (see this demo of Muse Glimmer 1.5 from ariwilson on HackerNews ). So I thought I might give it another shot.
The problem is: How? Should I use Ollama? Splash? Unsloth? oMLX? LM Studio? What is faster?
To my surprise I couldn’t find a post on HackerNews, where there is a direct comparison of the latest and greatest local LLM engines/apps.
And it turns out, the difference between tools can be pretty big: It decides if you wait 3 or 11 minutes for the result of your prompt.
The wild jungle of local LLM engines
First off, there are about a dozen apps to run local LLMs, but as far as I could find, there are only three engine families running underneath them:
mlx-lm A library from Apple that runs the inference with MLX (also Apple’s framework) underneath.
llama.cpp Started by Georgi Gerganov to run Facebook’s LLaMA models. Runs a framework called ggml underneath.
splash Very specialized engine. Claims to be very speedy, because of the use of speculative decoding and “specialized metal kernels”. Only supports some models.
Different apps use different frameworks to run the models:
Ollama the app that I used two years ago for testing
external models can be run through it, but it’s not a default choice
recognizes models from the Hugging Face hub by default
recognizes models from the Hugging Face hub by default
Quick intro into model variant descriptions / abbreviations
Quantization : Roughly how many bits does each model weight have? For local inference on my machine 4-bit or 6-bit is typical, but that depends on many factors. Fewer bits means less quality, but usually also faster speed. So Q4 , Q6 , Q8 means roughly the bits per weight.
Names like UD-Q4_K_XL or oQ4e are dynamic quantization sizes. Meaning some layers get more bits per weight and others get fewer.
Format : llama.cpp and Splash read GGUF files, MLX needs, well, the MLX format. That’s why I couldn’t use the same model variant in all tests. It basically determines how the weights are structured and saved.
Speculative decoding : a small “assistant model” is run, which generates more than one token in a go and the big model checks them. If the tokens are correct, they are kept. DFlash2 is a method for doing this. It’s built by Inco, the same company that developed Splash.
Size : 30B means 30 billion parameters / weights.
One of the important things when playing around with local models is speed: I want a good result, but I also want it as fast as possible. So I will measure if we get any speed gain from using one or the other inference engine.
I will compare those LLM engines: MLX through oMLX & Ollama, llama.cpp through Unsloth, Splash through oMLX.
The demos and feedback for Muse Glimmer 1.5 seemed very positive, so we try this as our model. It’s also a relatively big model that still fits in my RAM.
As I’m not designing a benchmark here, I’m testing this from an end user perspective.
I will use three real world prompts for evaluation:
Local Analysis of fitness data. I recently got a power meter for my bike and I wanted an analysis of what I could do better on my next ride. Show full prompt Analyze the Garmin activity file at ./ride.fit. It is a short, easy bike ride and my first one with a power meter. I'm a [type] endurance athlete and weigh [weight]. I'm [age] years old. Currently, [hours] training hours per week and I'm [sex].
1. Calculate my best average power over 1, 5 and 20 minutes, in watts and W/kg.
2. Compare these values with typical ranges for hobby cyclists. Take into account that this was an easy ride, not an all-out effort, and say what the data can and cannot tell about my fitness.
3. Give me the three most useful things to do differently on my next ride, each backed by a number from the file.
Write me the report as report.html
Finding a forgotten HackerNews Post. Firefox’s history UI makes it notoriously difficult to find pages you visited, especially if you know only related information. Show full prompt I want to query my local firefox history db. I opened this url `https://claude.ai/artifact/R2bfZSU7r7rdPU54cqsSZx` after reading a HackerNews `https://news.ycombinator.com/` comment section. I have since opened the claude url again. Please give me the relevant comment section based on the ./places.sqlite file.
Building a cute little dancing robot. Show full prompt Build a 3D dancing robot as a single HTML file I can open in my browser. You can load Three.js from a CDN. The robot should be cute and hang from a wall. It should be an arm with 5 servo joints: a rotating base, a shoulder pitch, an elbow pitch, a neck pitch and a head roll. There should be a slider to adjust the speed of the animation from 1x-3x. Output it as robot.html and don't test it.
Those are prompts that you probably want a local LLM to handle and not a cloud inference provider.
As this is a real world scenario I will also use my agent harness of choice Pi .
I built a custom Pi extension, which lets me evaluate a single shot prompt based on the following metrics:
Decode speed Decode is the actual writing of output tokens (including reasoning tokens).
Prefill speed Prefill is reading and parsing the prompt.
What I took care of before testing each scenario:
Cleared cache before running each prompt, so that a cached prompt will not lead to different results.
Let the MacBook cool down before any new prompt
MacBook was fully charged and plugged into power the whole time.
At a given time only Ghostty with pi, a text editor with this blog article and the LLM engine was running.
Because of this setup, there are several shortcomings:
An engine may perform better on another model than Muse Glimmer 1.5
An engine may perform better on different prompts.
This is only tested on my MacBook, I have no data for other hardware.
Each prompt ran only once. So there is not enough data for a median or something similar, but I need my MacBook back.
The comparison gets tested on a MacBook Pro 14" with an M4 Pro and 48 GB of unified memory .
I will use Muse Glimmer 1.5 30B, medium reasoning, 64k context configured in pi .
I will run every engine with a model of “Muse Glimmer 1.5”. Ollama by default only gives you one model option, so I chose the official one. MLX needs by default a different model, because it needs, well, the MLX format.
Speed (fitness / firefox / robot)
Speculative decoding (fitness / firefox / robot)
Calculated from the engine logs.
Quality-wise, the results all seemed very comparable. I couldn’t really detect a fault or big mistake anywhere.
Based on those 3 runs (4 if you count one failed run, because the context window was too small), I calculated a time adjusted to the output tokens. I did this because all runs are the same model and I suspect a higher output token usage was just because of a few bad tokens and bad luck. This is a hypothesis. However, it doesn’t change which combination was the fastest in all 3 runs.
token_adjusted_time = (average input tokens of all four / prefill speed) + (average output tokens of all 4 / decode speed)
Token-adjusted time Show data Engine Fitness Firefox Robot oMLX + Splash 8:10 2:45 3:08 Ollama 13:39 5:46 4:29 Unsloth 17:57 7:20 7:16 oMLX + MLX 22:00 8:34 9:51 As you can see Splash stomps the competition in every discipline. It had a higher decode token speed in every discipline, and it also notably had a way faster prefill speed.
I suspect oMLX + MLX will run much faster, if I also turn on speculative decoding, which is turned off by default. I will test that, but not now, because this post frankly cost too much time already. I would also love to try raw Splash instead of going through oMLX.
oMLX seems to be the most interesting option, especially because GGUF models can be served with Splash. Their promise of 2-3x faster speed really seems to hold up. What I also like is that oMLX also searches the Hugging Face directories for models. Both DFlash2 and Splash seem very promising, both developed by Inco.
Either way, see you next time.
This post was written by a human, but proofread by Claude for syntax, grammar and logical errors.
Back to Homepage eitherway – the blog with the one-eyed monster
