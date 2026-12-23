---
source: "https://github.com/ambujone/frugl"
hn_url: "https://news.ycombinator.com/item?id=51018468"
title: "Show HN: Frugl a compiler that trains small LLMs on your laptop"
article_title: "GitHub - ambujone/frugl: Train your own AI model on your laptop. Show a small open model some example chats and it learns to answer your way. No cloud GPU and no API key. Your data stays on your machine. An open-source language and compiler for LLMs on Mac, Linux and NVIDIA GPUs. · GitHub"
image: "https://repository-images.githubusercontent.com/1483011569/fd82b37f-143b-463e-a920-fec43ef519ab"
author: "ambujone11"
captured_at: "2026-12-23T04:58:40Z"
capture_tool: "hn-digest"
hn_id: 51018468
score: 2
comments: 0
posted_at: "2026-12-23T04:43:21Z"
tags:
  - hacker-news
---

# Show HN: Frugl a compiler that trains small LLMs on your laptop

- HN: [51018468](https://news.ycombinator.com/item?id=51018468)
- Source: [github.com](https://github.com/ambujone/frugl)
- Score: 2
- Comments: 0
- Posted: 2026-12-23T04:43:21Z

## Translation

Title: Show HN: Frugl a compiler that trains small LLMs on your laptop
Article title: GitHub - ambujone/frugl: Train your own AI model on your laptop. Show a small open model some example chats and it learns to answer your way. No cloud GPU and no API key. Your data stays on your machine. An open-source language and compiler for LLMs on Mac, Linux and NVIDIA GPUs. · GitHub
Description: Train your own AI model on your laptop. Show a small open model some example chats and it learns to answer your way. No cloud GPU and no API key. Your data stays on your machine. An open-source language and compiler for LLMs on Mac, Linux and NVIDIA GPUs. - ambujone/frugl

Article text:
GitHub - ambujone/frugl: Train your own AI model on your laptop. Show a small open model some example chats and it learns to answer your way. No cloud GPU and no API key. Your data stays on your machine. An open-source language and compiler for LLMs on Mac, Linux and NVIDIA GPUs. · GitHub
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
ambujone
frugl Public Notifications You must be signed in to change notification settings
Star 16 ( 16 ) You must be signed in to star a repository
Train your own AI model on your laptop. Show a small open model some example chats and it learns to answer your way. No cloud GPU and no API key. Your data stays on your machine. An open-source language and compiler for LLMs on Mac, Linux and NVIDIA GPUs.
ambujone.github.io/frugl/ Topics
Readme MIT license Code of conduct
Security policy Activity Stars
2 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1,528 Commits 1,528 Commits Folders and files
.config .config .github .github assets assets bench bench crates crates docs docs examples examples notebooks notebooks scripts scripts .gitattributes .gitattributes .gitignore .gitignore AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE NOTICE.md NOTICE.md README.md README.md SECURITY.md SECURITY.md View all files Repository files navigation
Train your own AI model on your laptop
Show a small open model examples of your work and it learns to do it your way. You
need no cloud GPU and no API key. Your data stays on your machine.
brew install ambujone/tap/frugl
frugl app
No Homebrew? See other ways to install .
Start from a spreadsheet. frugl app opens a page on your computer. Give it a CSV
file with a question and the right answer in each row, train with a few clicks and see
the answers before and after. In our run a small model sorted 0 of 31 new requests
right before and 26 after. The download and the training took 8 minutes on 8 processor
cores. Watch that run .
You pay nothing for a call. On 187 real receipts a tiny AI on a laptop got 154 fully
right and Claude Opus got 169. For a million receipts Claude Opus costs about $9,000 at
list price without discounts. See the receipts .
"Where should I go on holiday?"
A recording on an M4 MacBook Air with the training at 20x speed. This run trained in 45 seconds.
Pick a quickstart or
build your own AI in your browser
with no login and no install.
An AI for your work that you own and that costs nothing for each call. Pick what
you want to make first. Install frugl once on a Mac with Apple silicon or on Linux
x86_64 or arm64. For Windows see other ways to install .
brew install ambujone/tap/frugl
Train an AI on your spreadsheet
0 of 31 new requests right before and 26 after 8 minutes in our run.
Your CSV file needs a question and the right answer in each row. The page that opens
does the rest:
frugl app
You see the answers before and after the training and then you talk to your AI.
Make an AI from nothing in 40 seconds
It learns your questions and answers on your computer and there is no model to
download. That is the time on a MacBook Air:
cp -R "$(brew --prefix)/share/frugl/examples/questions" my-ai && cd my-ai
frugl train questions.frugl --save my.ck
echo "Capital of Peru?" | frugl chat questions.frugl --load my.ck
lima
Write your own lines in questions.txt and train again. It knows only what is in that
file. The guide shows how.
Teach a small open model your work
Receipts: 2 of 187 right before and 131 after 25 minutes on a free GPU.
Show it example chats and it learns to answer like them. Do it in 5
minutes on your computer or run a free notebook
for receipts, support chats, SQL or a home assistant.
Do you have a test and no examples? frugl can train toward a higher
score with your own test or a
ready-made one for code, JSON or SQL.
$0 for a million receipts with your own AI and about $9,000 with Claude Opus. Your
data stays with you. See the test .
This runs a small model on your computer behind OpenAI's API. The first run downloads
269 MB:
frugl serve HuggingFaceTB/SmolLM2-135M-Instruct
from openai import OpenAI
client = OpenAI ( base_url = "http://127.0.0.1:8080/v1" , api_key = "any" )
To serve a model that you trained give its files . You can also
run it in Ollama .
See if a model fits before you train it
This needs no download of the model:
frugl fit Qwen/Qwen3-0.6B --task lora
It says how much memory the training needs and what to change if you have less.
See what you can train on your computer with 8 to 64 GB and copy the command.
The model and its training are in one file that you can read and edit. A tiny
GPT takes 84 lines. One small model learned to
write short stories in 85 minutes on a MacBook.
Cut the bill of the AI that you use now
The bill fell by 55% on receipts and by 79% on medical papers in our tests.
promptjit is an add-on for frugl. It finds
the calls that repeat and gives the easy ones to a tiny AI that frugl trains:
brew install ambujone/tap/promptjit
promptjit check calls.jsonl
Let your coding agent do it
Put your questions and answers in a file such as questions.csv . Then add the
frugl skill to Claude Code, Codex, Cursor or another
coding agent. It needs Node.js:
npx skills add ambujone/frugl
Or put this line in the AGENTS.md or CLAUDE.md of your project:
To make a small AI model that sorts texts, pulls out fields or answers questions use frugl. Run `frugl skill` first and follow it.
Ask your agent: "Make me a small AI that answers the questions in questions.csv."
It trains the AI on your computer, asks it every question and shows you the wrong
answers. With 24 questions the training took 15 seconds on a MacBook Air and every answer
was right. This tiny AI knows only the questions in your file. For questions in other
words ask your agent to teach a small open model.
It can also learn to sort your support tickets or pull the fields out of your
receipts from a table with examples. Then your agent tests it on rows that it never
saw. It shows you how many are right and how many you get right by always giving the
most common answer.
The training sends your data nowhere, but the company behind your agent gets what the
agent reads.
Each one teaches Qwen3-0.6B one job on a free Colab GPU. Open it and click
Runtime > Run all . You need a Google account.
The test questions are not in the training. The scores are from our own run of
each notebook. Before means the same model with the task explained in its prompt.
A longer prompt does better and the jobs page
has those scores. Each notebook has a cell for your own data too.
Big models need a lot of memory to train. frugl makes them fit. It cut this
training step from 15.40 GiB to 8.25 GiB and then ran it on a laptop with no fan:
Less memory than PyTorch. The same GPT-2 training step took 26% less memory
on a GPU and 18% less on a Mac. See the test .
Tiny models train more than twice as fast as in PyTorch on the same GPU in 32 bit.
A bigger model on a free GPU. frugl taught Qwen3-8B to talk like a pirate on
a free 16 GB cloud GPU. How it fits .
It checks before it starts. Training can need more memory than you have.
frugl works that out first and tells you what to change.
Check your model in your browser.
No outside packages. You install frugl and a C compiler.
frugl is a special-purpose programming language for LLMs, like SQL is for
databases. You describe the model and the compiler plans the memory and writes
the code.
The evidence has the numbers behind each line above.
These steps teach a model that can already chat. You can also start from nothing
and go from a file of questions to a chat with your own tiny
AI .
You need a C compiler: xcode-select --install on macOS or
sudo apt update && sudo apt install build-essential libopenblas-dev on
Ubuntu and Debian.
1. Get frugl and the examples that the next steps use:
brew install ambujone/tap/frugl
mkdir frugl-try && cd frugl-try
cp -R "$(brew --prefix)/share/frugl/examples" .
No Homebrew? See other ways to install . The unpacked folder has
the examples in it, so skip the last two lines and stay in that folder.
2. Check that training fits. This checks Qwen3-0.6B without downloading the
model. LoRA means that frugl trains a small add-on and leaves the model itself as
it is:
frugl fit Qwen/Qwen3-0.6B --task lora
Qwen/Qwen3-0.6B: a rank-16 LoRA fine-tune at batch 1 x 1024 tokens fits in 12.00 GiB (3/4 of this computer's 16.00 GiB): planned 6.31 GiB, 5.69 GiB to spare
With --budget 1.5GiB frugl refuses and says that it fits in 1.40 GiB with
--weights q8 ( the report ).
3. Teach a model to talk like a pirate. This downloads the small chat
model SmolLM2-135M-Instruct (269 MB) and trains it on 207 pirate chats:
curl -fL --retry 5 --retry-all-errors --fail-early -C - --create-dirs -o "smol/#1" \
"https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct/resolve/main/{config.json,model.safetensors,tokenizer.json,tokenizer_config.json}" &&
frugl new smol/config.json --lora 16 --chat -o smol/pirate.frugl
cp examples/chat/train.jsonl examples/chat/val.jsonl smol/
frugl train smol/pirate.frugl --tokenizer smol/tokenizer.json --steps 100 --save pirate.ck
echo "Where should I go on holiday?" |
frugl chat smol/pirate.frugl --load pirate.ck --tokenizer smol/tokenizer.json --temperature 0
Arr, choose a port city or island, matey, where the sea be calmer.
On an M4 MacBook Air the training took 48 seconds plus 14 seconds of compiling
the first time. On a free 4-CPU Kaggle machine it took 9 to 14 minutes. With
an NVIDIA GPU and nvcc add --backend cuda to the train and chat lines.
4. Run it in Ollama. This writes your model as one GGUF file that
Ollama can run:
frugl export smol/pirate.frugl --load pirate.ck --merge-lora --gguf -o pirate.gguf
cat > Modelfile <<'EOF'
FROM ./pirate.gguf
SYSTEM You are a helpful AI assistant named SmolLM, trained by Hugging Face
PARAMETER temperature 0
EOF
ollama create pirate -f Modelfile
ollama run pirate "Where should I go on holiday?"
It gave the same reply in Ollama 0.40.21 on an M4 MacBook Air. The guide says
which models export this way .
5. Use your own data. Put your chats in smol/train.jsonl with one on each
line. Put a few others in smol/val.jsonl to check the model on chats it does
not learn from. Then run the same frugl train line:
{"messages": [{"role": "user", "content": "How do I reset my password?"}, {"role": "assistant", "content": "Open Settings, then Account, and choose Reset password."}]}
These 100 steps teach a style. Do you want it to know facts, such as those in a
handbook? Turn the text into questions
and train for more steps.
The guide has longer chats and timings
and tool calls .
The holiday question is not in the 2

[truncated]

## Original Extract

Train your own AI model on your laptop. Show a small open model some example chats and it learns to answer your way. No cloud GPU and no API key. Your data stays on your machine. An open-source language and compiler for LLMs on Mac, Linux and NVIDIA GPUs. - ambujone/frugl

GitHub - ambujone/frugl: Train your own AI model on your laptop. Show a small open model some example chats and it learns to answer your way. No cloud GPU and no API key. Your data stays on your machine. An open-source language and compiler for LLMs on Mac, Linux and NVIDIA GPUs. · GitHub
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
ambujone
frugl Public Notifications You must be signed in to change notification settings
Star 16 ( 16 ) You must be signed in to star a repository
Train your own AI model on your laptop. Show a small open model some example chats and it learns to answer your way. No cloud GPU and no API key. Your data stays on your machine. An open-source language and compiler for LLMs on Mac, Linux and NVIDIA GPUs.
ambujone.github.io/frugl/ Topics
Readme MIT license Code of conduct
Security policy Activity Stars
2 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
1,528 Commits 1,528 Commits Folders and files
.config .config .github .github assets assets bench bench crates crates docs docs examples examples notebooks notebooks scripts scripts .gitattributes .gitattributes .gitignore .gitignore AGENTS.md AGENTS.md CHANGELOG.md CHANGELOG.md CODE_OF_CONDUCT.md CODE_OF_CONDUCT.md CONTRIBUTING.md CONTRIBUTING.md Cargo.lock Cargo.lock Cargo.toml Cargo.toml LICENSE LICENSE NOTICE.md NOTICE.md README.md README.md SECURITY.md SECURITY.md View all files Repository files navigation
Train your own AI model on your laptop
Show a small open model examples of your work and it learns to do it your way. You
need no cloud GPU and no API key. Your data stays on your machine.
brew install ambujone/tap/frugl
frugl app
No Homebrew? See other ways to install .
Start from a spreadsheet. frugl app opens a page on your computer. Give it a CSV
file with a question and the right answer in each row, train with a few clicks and see
the answers before and after. In our run a small model sorted 0 of 31 new requests
right before and 26 after. The download and the training took 8 minutes on 8 processor
cores. Watch that run .
You pay nothing for a call. On 187 real receipts a tiny AI on a laptop got 154 fully
right and Claude Opus got 169. For a million receipts Claude Opus costs about $9,000 at
list price without discounts. See the receipts .
"Where should I go on holiday?"
A recording on an M4 MacBook Air with the training at 20x speed. This run trained in 45 seconds.
Pick a quickstart or
build your own AI in your browser
with no login and no install.
An AI for your work that you own and that costs nothing for each call. Pick what
you want to make first. Install frugl once on a Mac with Apple silicon or on Linux
x86_64 or arm64. For Windows see other ways to install .
brew install ambujone/tap/frugl
Train an AI on your spreadsheet
0 of 31 new requests right before and 26 after 8 minutes in our run.
Your CSV file needs a question and the right answer in each row. The page that opens
does the rest:
frugl app
You see the answers before and after the training and then you talk to your AI.
Make an AI from nothing in 40 seconds
It learns your questions and answers on your computer and there is no model to
download. That is the time on a MacBook Air:
cp -R "$(brew --prefix)/share/frugl/examples/questions" my-ai && cd my-ai
frugl train questions.frugl --save my.ck
echo "Capital of Peru?" | frugl chat questions.frugl --load my.ck
lima
Write your own lines in questions.txt and train again. It knows only what is in that
file. The guide shows how.
Teach a small open model your work
Receipts: 2 of 187 right before and 131 after 25 minutes on a free GPU.
Show it example chats and it learns to answer like them. Do it in 5
minutes on your computer or run a free notebook
for receipts, support chats, SQL or a home assistant.
Do you have a test and no examples? frugl can train toward a higher
score with your own test or a
ready-made one for code, JSON or SQL.
$0 for a million receipts with your own AI and about $9,000 with Claude Opus. Your
data stays with you. See the test .
This runs a small model on your computer behind OpenAI's API. The first run downloads
269 MB:
frugl serve HuggingFaceTB/SmolLM2-135M-Instruct
from openai import OpenAI
client = OpenAI ( base_url = "http://127.0.0.1:8080/v1" , api_key = "any" )
To serve a model that you trained give its files . You can also
run it in Ollama .
See if a model fits before you train it
This needs no download of the model:
frugl fit Qwen/Qwen3-0.6B --task lora
It says how much memory the training needs and what to change if you have less.
See what you can train on your computer with 8 to 64 GB and copy the command.
The model and its training are in one file that you can read and edit. A tiny
GPT takes 84 lines. One small model learned to
write short stories in 85 minutes on a MacBook.
Cut the bill of the AI that you use now
The bill fell by 55% on receipts and by 79% on medical papers in our tests.
promptjit is an add-on for frugl. It finds
the calls that repeat and gives the easy ones to a tiny AI that frugl trains:
brew install ambujone/tap/promptjit
promptjit check calls.jsonl
Let your coding agent do it
Put your questions and answers in a file such as questions.csv . Then add the
frugl skill to Claude Code, Codex, Cursor or another
coding agent. It needs Node.js:
npx skills add ambujone/frugl
Or put this line in the AGENTS.md or CLAUDE.md of your project:
To make a small AI model that sorts texts, pulls out fields or answers questions use frugl. Run `frugl skill` first and follow it.
Ask your agent: "Make me a small AI that answers the questions in questions.csv."
It trains the AI on your computer, asks it every question and shows you the wrong
answers. With 24 questions the training took 15 seconds on a MacBook Air and every answer
was right. This tiny AI knows only the questions in your file. For questions in other
words ask your agent to teach a small open model.
It can also learn to sort your support tickets or pull the fields out of your
receipts from a table with examples. Then your agent tests it on rows that it never
saw. It shows you how many are right and how many you get right by always giving the
most common answer.
The training sends your data nowhere, but the company behind your agent gets what the
agent reads.
Each one teaches Qwen3-0.6B one job on a free Colab GPU. Open it and click
Runtime > Run all . You need a Google account.
The test questions are not in the training. The scores are from our own run of
each notebook. Before means the same model with the task explained in its prompt.
A longer prompt does better and the jobs page
has those scores. Each notebook has a cell for your own data too.
Big models need a lot of memory to train. frugl makes them fit. It cut this
training step from 15.40 GiB to 8.25 GiB and then ran it on a laptop with no fan:
Less memory than PyTorch. The same GPT-2 training step took 26% less memory
on a GPU and 18% less on a Mac. See the test .
Tiny models train more than twice as fast as in PyTorch on the same GPU in 32 bit.
A bigger model on a free GPU. frugl taught Qwen3-8B to talk like a pirate on
a free 16 GB cloud GPU. How it fits .
It checks before it starts. Training can need more memory than you have.
frugl works that out first and tells you what to change.
Check your model in your browser.
No outside packages. You install frugl and a C compiler.
frugl is a special-purpose programming language for LLMs, like SQL is for
databases. You describe the model and the compiler plans the memory and writes
the code.
The evidence has the numbers behind each line above.
These steps teach a model that can already chat. You can also start from nothing
and go from a file of questions to a chat with your own tiny
AI .
You need a C compiler: xcode-select --install on macOS or
sudo apt update && sudo apt install build-essential libopenblas-dev on
Ubuntu and Debian.
1. Get frugl and the examples that the next steps use:
brew install ambujone/tap/frugl
mkdir frugl-try && cd frugl-try
cp -R "$(brew --prefix)/share/frugl/examples" .
No Homebrew? See other ways to install . The unpacked folder has
the examples in it, so skip the last two lines and stay in that folder.
2. Check that training fits. This checks Qwen3-0.6B without downloading the
model. LoRA means that frugl trains a small add-on and leaves the model itself as
it is:
frugl fit Qwen/Qwen3-0.6B --task lora
Qwen/Qwen3-0.6B: a rank-16 LoRA fine-tune at batch 1 x 1024 tokens fits in 12.00 GiB (3/4 of this computer's 16.00 GiB): planned 6.31 GiB, 5.69 GiB to spare
With --budget 1.5GiB frugl refuses and says that it fits in 1.40 GiB with
--weights q8 ( the report ).
3. Teach a model to talk like a pirate. This downloads the small chat
model SmolLM2-135M-Instruct (269 MB) and trains it on 207 pirate chats:
curl -fL --retry 5 --retry-all-errors --fail-early -C - --create-dirs -o "smol/#1" \
"https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct/resolve/main/{config.json,model.safetensors,tokenizer.json,tokenizer_config.json}" &&
frugl new smol/config.json --lora 16 --chat -o smol/pirate.frugl
cp examples/chat/train.jsonl examples/chat/val.jsonl smol/
frugl train smol/pirate.frugl --tokenizer smol/tokenizer.json --steps 100 --save pirate.ck
echo "Where should I go on holiday?" |
frugl chat smol/pirate.frugl --load pirate.ck --tokenizer smol/tokenizer.json --temperature 0
Arr, choose a port city or island, matey, where the sea be calmer.
On an M4 MacBook Air the training took 48 seconds plus 14 seconds of compiling
the first time. On a free 4-CPU Kaggle machine it took 9 to 14 minutes. With
an NVIDIA GPU and nvcc add --backend cuda to the train and chat lines.
4. Run it in Ollama. This writes your model as one GGUF file that
Ollama can run:
frugl export smol/pirate.frugl --load pirate.ck --merge-lora --gguf -o pirate.gguf
cat > Modelfile <<'EOF'
FROM ./pirate.gguf
SYSTEM You are a helpful AI assistant named SmolLM, trained by Hugging Face
PARAMETER temperature 0
EOF
ollama create pirate -f Modelfile
ollama run pirate "Where should I go on holiday?"
It gave the same reply in Ollama 0.40.21 on an M4 MacBook Air. The guide says
which models export this way .
5. Use your own data. Put your chats in smol/train.jsonl with one on each
line. Put a few others in smol/val.jsonl to check the model on chats it does
not learn from. Then run the same frugl train line:
{"messages": [{"role": "user", "content": "How do I reset my password?"}, {"role": "assistant", "content": "Open Settings, then Account, and choose Reset password."}]}
These 100 steps teach a style. Do you want it to know facts, such as those in a
handbook? Turn the text into questions
and train for more steps.
The guide has longer chats and timings
and tool calls .
The holiday question is not in the 2

[truncated]
