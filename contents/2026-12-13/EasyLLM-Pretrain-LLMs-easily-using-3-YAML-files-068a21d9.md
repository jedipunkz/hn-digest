---
source: "https://github.com/noahdeangelis/EasyLLM"
hn_url: "https://news.ycombinator.com/item?id=50874260"
title: "EasyLLM – Pretrain LLMs easily using 3 YAML files"
article_title: "GitHub - noahdeangelis/EasyLLM: A lightweight, YAML-configurable framework for pretraining LLMs from scratch. Configure your datasets, model architecture, training parameters and custom BPE tokenizer using just three simple YAML files. Then start pretraining, EasyLLM handles the rest. · GitHub"
image: "https://opengraph.githubassets.com/fdb000ba63db167b25e30f68d32ed420cd637f40d616a6b740d760696d6a1b54/noahdeangelis/EasyLLM"
author: "noahdeangelis"
captured_at: "2026-12-13T09:27:55Z"
capture_tool: "hn-digest"
hn_id: 50874260
score: 1
comments: 1
posted_at: "2026-12-13T09:19:35Z"
tags:
  - hacker-news
---

# EasyLLM – Pretrain LLMs easily using 3 YAML files

- HN: [50874260](https://news.ycombinator.com/item?id=50874260)
- Source: [github.com](https://github.com/noahdeangelis/EasyLLM)
- Score: 1
- Comments: 1
- Posted: 2026-12-13T09:19:35Z

## Translation

Title: EasyLLM – Pretrain LLMs easily using 3 YAML files
Article title: GitHub - noahdeangelis/EasyLLM: A lightweight, YAML-configurable framework for pretraining LLMs from scratch. Configure your datasets, model architecture, training parameters and custom BPE tokenizer using just three simple YAML files. Then start pretraining, EasyLLM handles the rest. · GitHub
Description: A lightweight, YAML-configurable framework for pretraining LLMs from scratch. Configure your datasets, model architecture, training parameters and custom BPE tokenizer using just three simple YAML files. Then start pretraining, EasyLLM handles the rest. - noahdeangelis/EasyLLM

Article text:
GitHub - noahdeangelis/EasyLLM: A lightweight, YAML-configurable framework for pretraining LLMs from scratch. Configure your datasets, model architecture, training parameters and custom BPE tokenizer using just three simple YAML files. Then start pretraining, EasyLLM handles the rest. · GitHub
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
noahdeangelis
EasyLLM Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
A lightweight, YAML-configurable framework for pretraining LLMs from scratch. Configure your datasets, model architecture, training parameters and custom BPE tokenizer using just three simple YAML files. Then start pretraining, EasyLLM handles the rest.
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
3 Commits 3 Commits Folders and files
configs configs scripts scripts .gitignore .gitignore LICENSE LICENSE README.md README.md requirements.txt requirements.txt View all files Repository files navigation
Pretrain language models from scratch with simple YAML configuration.
EasyLLM is a lightweight, yaml configured language model pretraining framework built with PyTorch and Hugging Face.
Configure your model architecture, training parameters, tokenizer and dataset mixture through just 3 YAML files. The training pipeline handles dataset streaming, processing, tokenization, sharding, checkpointing and model saving.
No complicated training scripts to write. Just configure and train.
The tokenizer is automatically built using your chosen data for your LLM, then for pretraining the datasets are streamed, automatically tokenized, then saved ready for use.
YAML Configuration — Configure model architecture, training parameters and datasets without modifying the training scripts.
Custom Tokenizers — Build your own BPE tokenizer using your selected training datasets.
Dataset Streaming — Stream datasets directly from Hugging Face and tokenize without downloading entire datasets beforehand.
Dataset Mixtures — Combine multiple datasets using configurable token-based proportions.
Token Sharding — Process datasets into binary NumPy shards for efficient loading.
Memory-Mapped Loading — Read token shards without loading the entire dataset into RAM.
Checkpointing — Automatically save training checkpoints, optimizer states and RNG states.
Training Resumption — Resume interrupted training from a saved checkpoint.
Flexible Architecture — Configure model dimensions, attention heads, KV heads, vocabulary size and context length.
Mixed Precision — Supports BF16 training on compatible NVIDIA GPUs.
Generation Testing — Generate sample outputs during training to monitor model progress.
git clone https://github.com/noahdeangelis/EasyLLM.git
cd EasyLLM
Create a virtual environment:
python -m venv .venv
Activate it:
source .venv/bin/activate
Windows:
powershell .venv\Scripts\activate
pip install -r requirements.txt
Configuration
EasyLLM uses three YAML configuration files.
Configure the model architecture and dimensions.
model :
name : my-model
architecture : llama
vocab_size : 32000
hidden_size : 1024
num_layers : 24
num_attention_heads : 16
num_key_value_heads : 4
intermediate_size : 2816
max_position_embeddings : 2048
rope_theta : 10000
rms_norm_eps : 0.00001
tie_word_embeddings : true
These settings define the model's vocabulary, hidden dimensions, transformer layers, attention configuration and context length.
The current training implementation uses a Llama-style causal language model.
This example creates a ~300M model with a context of 2k
Configure the training process.
training :
seed : 42
batch_size : 2
gradient_accumulation_steps : 8
learning_rate : 0.0003
weight_decay : 0.1
warmup_steps : 2000
max_steps : 0
save_steps : 10000
eval_steps : 10000
precision : bf16
gradient_checkpointing : false
min_lr : 0.00003
log_every : 10
use_compile : true
checkpoint_dir : ./checkpoints
model_output_dir : ./models/EasyLLM-output
resume_from : null
The effective batch size is:
batch_size × gradient_accumulation_steps
max_steps controls the maximum number of optimizer steps. Set it to 0 to use the entire available training dataset.
Configure your datasets, tokenizer, processing pipeline and dataset mixture.
Datasets are loaded directly from Hugging Face.
datasets :
- name : fineweb_edu
enabled : true
category : english
source :
type : huggingface
repository : HuggingFaceFW/fineweb-edu
config : sample-10BT
split : train
revision : main
processing :
text_column : text
min_characters : 200
remove_empty : true
deduplicate : true
download :
streaming : true
max_samples : null
You can define multiple datasets and group them into categories.
Category weights determine the proportion of training tokens allocated to each category.
mixture :
strategy : weighted
shuffle : true
seed : 42
categories :
english :
weight : 0.75
enabled : true
mathematics :
weight : 0.25
enabled : true
This allocates approximately 75% of training tokens to English and 25% to mathematics.
The workflow consists of three main stages.
python scripts/build_tokenizer.py
The tokenizer builder samples text from your configured datasets and trains a BPE tokenizer.
The vocabulary size, sampling budget and minimum token frequency are configurable.
The tokenizer is saved to the location specified in configs/data.yaml .
python scripts/download_data.py
This pipeline:
Loads your configured Hugging Face datasets.
Streams and processes the documents.
Allocates tokens according to your dataset mixture.
Creates the training and validation datasets (Validation data is collected separately from the training data as a continuation of the datasets. The configured validation percentage determines the additional number of tokens collected relative to the training token target.).
Writes tokenized data into binary NumPy shards.
The default configuration uses a 99% training and 1% validation split.
python scripts/pretrain.py
EasyLLM initializes the model using your configuration and begins pretraining.
Training automatically handles:
Optimizer and learning rate scheduling.
The trained model and tokenizer are saved to your configured output directory.
EasyLLM supports resuming training from saved checkpoints.
To resume from the latest checkpoint:
python scripts/pretrain.py --resume-from checkpoints/checkpoint_latest.pth
Checkpoints preserve model weights, optimizer state, scheduler state, dataset position and random number generator states.
This allows training to continue after interruptions without restarting from the beginning.
EasyLLM includes a small browser-based tokenizer viewer.
python scripts/test_tokenizer.py
By default, it starts a local server on port 1234 .
Open http://localhost:1234 in your browser to inspect tokenization and decode token sequences.
It shows colored boxes behind each token to visualise your tokenizer.
A CUDA-compatible NVIDIA GPU is recommended for practical pretraining performance. BF16 requires compatible GPU hardware.
A lightweight, YAML-configurable framework for pretraining LLMs from scratch. Configure your datasets, model architecture, training parameters and custom BPE tokenizer using just three simple YAML files. Then start pretraining, EasyLLM handles the rest.
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information

## Original Extract

A lightweight, YAML-configurable framework for pretraining LLMs from scratch. Configure your datasets, model architecture, training parameters and custom BPE tokenizer using just three simple YAML files. Then start pretraining, EasyLLM handles the rest. - noahdeangelis/EasyLLM

GitHub - noahdeangelis/EasyLLM: A lightweight, YAML-configurable framework for pretraining LLMs from scratch. Configure your datasets, model architecture, training parameters and custom BPE tokenizer using just three simple YAML files. Then start pretraining, EasyLLM handles the rest. · GitHub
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
noahdeangelis
EasyLLM Public Notifications You must be signed in to change notification settings
Star 1 ( 1 ) You must be signed in to star a repository
A lightweight, YAML-configurable framework for pretraining LLMs from scratch. Configure your datasets, model architecture, training parameters and custom BPE tokenizer using just three simple YAML files. Then start pretraining, EasyLLM handles the rest.
Readme MIT license Activity Stars
0 forks Report repository main Branches Tags Go to file Code Open more actions menu Latest commit
3 Commits 3 Commits Folders and files
configs configs scripts scripts .gitignore .gitignore LICENSE LICENSE README.md README.md requirements.txt requirements.txt View all files Repository files navigation
Pretrain language models from scratch with simple YAML configuration.
EasyLLM is a lightweight, yaml configured language model pretraining framework built with PyTorch and Hugging Face.
Configure your model architecture, training parameters, tokenizer and dataset mixture through just 3 YAML files. The training pipeline handles dataset streaming, processing, tokenization, sharding, checkpointing and model saving.
No complicated training scripts to write. Just configure and train.
The tokenizer is automatically built using your chosen data for your LLM, then for pretraining the datasets are streamed, automatically tokenized, then saved ready for use.
YAML Configuration — Configure model architecture, training parameters and datasets without modifying the training scripts.
Custom Tokenizers — Build your own BPE tokenizer using your selected training datasets.
Dataset Streaming — Stream datasets directly from Hugging Face and tokenize without downloading entire datasets beforehand.
Dataset Mixtures — Combine multiple datasets using configurable token-based proportions.
Token Sharding — Process datasets into binary NumPy shards for efficient loading.
Memory-Mapped Loading — Read token shards without loading the entire dataset into RAM.
Checkpointing — Automatically save training checkpoints, optimizer states and RNG states.
Training Resumption — Resume interrupted training from a saved checkpoint.
Flexible Architecture — Configure model dimensions, attention heads, KV heads, vocabulary size and context length.
Mixed Precision — Supports BF16 training on compatible NVIDIA GPUs.
Generation Testing — Generate sample outputs during training to monitor model progress.
git clone https://github.com/noahdeangelis/EasyLLM.git
cd EasyLLM
Create a virtual environment:
python -m venv .venv
Activate it:
source .venv/bin/activate
Windows:
powershell .venv\Scripts\activate
pip install -r requirements.txt
Configuration
EasyLLM uses three YAML configuration files.
Configure the model architecture and dimensions.
model :
name : my-model
architecture : llama
vocab_size : 32000
hidden_size : 1024
num_layers : 24
num_attention_heads : 16
num_key_value_heads : 4
intermediate_size : 2816
max_position_embeddings : 2048
rope_theta : 10000
rms_norm_eps : 0.00001
tie_word_embeddings : true
These settings define the model's vocabulary, hidden dimensions, transformer layers, attention configuration and context length.
The current training implementation uses a Llama-style causal language model.
This example creates a ~300M model with a context of 2k
Configure the training process.
training :
seed : 42
batch_size : 2
gradient_accumulation_steps : 8
learning_rate : 0.0003
weight_decay : 0.1
warmup_steps : 2000
max_steps : 0
save_steps : 10000
eval_steps : 10000
precision : bf16
gradient_checkpointing : false
min_lr : 0.00003
log_every : 10
use_compile : true
checkpoint_dir : ./checkpoints
model_output_dir : ./models/EasyLLM-output
resume_from : null
The effective batch size is:
batch_size × gradient_accumulation_steps
max_steps controls the maximum number of optimizer steps. Set it to 0 to use the entire available training dataset.
Configure your datasets, tokenizer, processing pipeline and dataset mixture.
Datasets are loaded directly from Hugging Face.
datasets :
- name : fineweb_edu
enabled : true
category : english
source :
type : huggingface
repository : HuggingFaceFW/fineweb-edu
config : sample-10BT
split : train
revision : main
processing :
text_column : text
min_characters : 200
remove_empty : true
deduplicate : true
download :
streaming : true
max_samples : null
You can define multiple datasets and group them into categories.
Category weights determine the proportion of training tokens allocated to each category.
mixture :
strategy : weighted
shuffle : true
seed : 42
categories :
english :
weight : 0.75
enabled : true
mathematics :
weight : 0.25
enabled : true
This allocates approximately 75% of training tokens to English and 25% to mathematics.
The workflow consists of three main stages.
python scripts/build_tokenizer.py
The tokenizer builder samples text from your configured datasets and trains a BPE tokenizer.
The vocabulary size, sampling budget and minimum token frequency are configurable.
The tokenizer is saved to the location specified in configs/data.yaml .
python scripts/download_data.py
This pipeline:
Loads your configured Hugging Face datasets.
Streams and processes the documents.
Allocates tokens according to your dataset mixture.
Creates the training and validation datasets (Validation data is collected separately from the training data as a continuation of the datasets. The configured validation percentage determines the additional number of tokens collected relative to the training token target.).
Writes tokenized data into binary NumPy shards.
The default configuration uses a 99% training and 1% validation split.
python scripts/pretrain.py
EasyLLM initializes the model using your configuration and begins pretraining.
Training automatically handles:
Optimizer and learning rate scheduling.
The trained model and tokenizer are saved to your configured output directory.
EasyLLM supports resuming training from saved checkpoints.
To resume from the latest checkpoint:
python scripts/pretrain.py --resume-from checkpoints/checkpoint_latest.pth
Checkpoints preserve model weights, optimizer state, scheduler state, dataset position and random number generator states.
This allows training to continue after interruptions without restarting from the beginning.
EasyLLM includes a small browser-based tokenizer viewer.
python scripts/test_tokenizer.py
By default, it starts a local server on port 1234 .
Open http://localhost:1234 in your browser to inspect tokenization and decode token sequences.
It shows colored boxes behind each token to visualise your tokenizer.
A CUDA-compatible NVIDIA GPU is recommended for practical pretraining performance. BF16 requires compatible GPU hardware.
A lightweight, YAML-configurable framework for pretraining LLMs from scratch. Configure your datasets, model architecture, training parameters and custom BPE tokenizer using just three simple YAML files. Then start pretraining, EasyLLM handles the rest.
Readme MIT license Activity Stars
0 forks Report repository Releases
© 2026 GitHub, Inc.
Footer navigation
Do not share my personal information
