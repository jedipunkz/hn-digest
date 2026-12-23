---
source: "https://langstruct.dev/"
hn_url: "https://news.ycombinator.com/item?id=51027425"
title: "LangStruct: Open-source structured extraction with LLMs"
article_title: "Python Structured Data Extraction with LLMs | LangStruct"
image: ""
author: "qhoxie"
captured_at: "2026-12-23T19:28:42Z"
capture_tool: "hn-digest"
hn_id: 51027425
score: 1
comments: 0
posted_at: "2026-12-23T19:06:26Z"
tags:
  - hacker-news
---

# LangStruct: Open-source structured extraction with LLMs

- HN: [51027425](https://news.ycombinator.com/item?id=51027425)
- Source: [langstruct.dev](https://langstruct.dev/)
- Score: 1
- Comments: 0
- Posted: 2026-12-23T19:06:26Z

## Translation

Title: LangStruct: Open-source structured extraction with LLMs
Article title: Python Structured Data Extraction with LLMs | LangStruct
Description: Extract typed, source-grounded data from unstructured text with Python, Pydantic schemas, and DSPy optimization.

Article text:
Skip to content LangStruct Search Ctrl K Cancel GitHub Select theme Dark Light Auto Getting Started Overview
Select theme Dark Light Auto On this page Overview
Unstructured in. Typed data out.
Turn unstructured text into clean, typed data. Define your schema with examples or Pydantic, extract with your preferred model, and trace results back to the source.
Patient John Smith was diagnosed with hypertension and prescribed lisinopril , 10mg daily .
from langstruct import LangStruct
# Define what you want to extract with a simple example extractor = LangStruct ( example = { " patient_name " : " John Doe " , " diagnosis " : " Type 2 Diabetes " , " medication " : " metformin " , " dosage " : " 500mg " } )
# Extract from any unstructured text text = " Patient John Smith diagnosed with hypertension, prescribed lisinopril 10mg daily. " result = extractor. extract ( text )
print ( result.entities ) # {"patient_name": "John Smith", "diagnosis": "hypertension", # "medication": "lisinopril", "dosage": "10mg"}
print ( result.sources ) # Inspect character spans in the original text
Why LangStruct
Section titled “Why LangStruct”
No Prompt Engineering
DSPy automatically optimizes prompts for accuracy. Focus on your data, not prompts.
Switch between any LLM (OpenAI, Claude, Gemini, local) and re-optimize for your use case.
Know exactly where each extracted value came from in the original text.
Never rewrite prompts when new models emerge - just change one line and re-optimize.
Section titled “When to Use LangStruct”
Perfect for:
Document processing : Invoices, medical records, legal contracts, reports
Data pipelines : Converting unstructured text to database records
RAG enhancement : Adding structured filters to semantic search
Compliance : Extracting required fields with source attribution
Research : Processing papers, patents, technical documents
Simple pattern matching (use regex instead)
When you have thousands of labeled examples (train a classifier)
Sub-100ms latency requirements (LLM calls take time)
Streaming/real-time extraction needs
Section titled “Limitations”
DSPy dependency : Built on DSPy for automatic prompt optimization
Optimization cost : Initial optimization requires 50-100 example calls
LLM costs : Each extraction is an LLM call (use caching)
No streaming : Extracts complete documents only
Context limits : Large documents need chunking
Section titled “Installation”
Terminal window pip install langstruct
# Set up any API key (choose one): export OPENAI_API_KEY = " sk-your-key " # OpenAI export GOOGLE_API_KEY = " your-key " # Google Gemini export ANTHROPIC_API_KEY = " sk-ant-key " # Claude models # Or use local models with Ollama (no API key needed)
Links: Documentation | GitHub | Examples
Open-source Python tools for structured, source-grounded data extraction.
© 2026 LangStruct. MIT License. Built with Astro .

## Original Extract

Extract typed, source-grounded data from unstructured text with Python, Pydantic schemas, and DSPy optimization.

Skip to content LangStruct Search Ctrl K Cancel GitHub Select theme Dark Light Auto Getting Started Overview
Select theme Dark Light Auto On this page Overview
Unstructured in. Typed data out.
Turn unstructured text into clean, typed data. Define your schema with examples or Pydantic, extract with your preferred model, and trace results back to the source.
Patient John Smith was diagnosed with hypertension and prescribed lisinopril , 10mg daily .
from langstruct import LangStruct
# Define what you want to extract with a simple example extractor = LangStruct ( example = { " patient_name " : " John Doe " , " diagnosis " : " Type 2 Diabetes " , " medication " : " metformin " , " dosage " : " 500mg " } )
# Extract from any unstructured text text = " Patient John Smith diagnosed with hypertension, prescribed lisinopril 10mg daily. " result = extractor. extract ( text )
print ( result.entities ) # {"patient_name": "John Smith", "diagnosis": "hypertension", # "medication": "lisinopril", "dosage": "10mg"}
print ( result.sources ) # Inspect character spans in the original text
Why LangStruct
Section titled “Why LangStruct”
No Prompt Engineering
DSPy automatically optimizes prompts for accuracy. Focus on your data, not prompts.
Switch between any LLM (OpenAI, Claude, Gemini, local) and re-optimize for your use case.
Know exactly where each extracted value came from in the original text.
Never rewrite prompts when new models emerge - just change one line and re-optimize.
Section titled “When to Use LangStruct”
Perfect for:
Document processing : Invoices, medical records, legal contracts, reports
Data pipelines : Converting unstructured text to database records
RAG enhancement : Adding structured filters to semantic search
Compliance : Extracting required fields with source attribution
Research : Processing papers, patents, technical documents
Simple pattern matching (use regex instead)
When you have thousands of labeled examples (train a classifier)
Sub-100ms latency requirements (LLM calls take time)
Streaming/real-time extraction needs
Section titled “Limitations”
DSPy dependency : Built on DSPy for automatic prompt optimization
Optimization cost : Initial optimization requires 50-100 example calls
LLM costs : Each extraction is an LLM call (use caching)
No streaming : Extracts complete documents only
Context limits : Large documents need chunking
Section titled “Installation”
Terminal window pip install langstruct
# Set up any API key (choose one): export OPENAI_API_KEY = " sk-your-key " # OpenAI export GOOGLE_API_KEY = " your-key " # Google Gemini export ANTHROPIC_API_KEY = " sk-ant-key " # Claude models # Or use local models with Ollama (no API key needed)
Links: Documentation | GitHub | Examples
Open-source Python tools for structured, source-grounded data extraction.
© 2026 LangStruct. MIT License. Built with Astro .
