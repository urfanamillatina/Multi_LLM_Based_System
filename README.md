<p align="center">
<h1 align="center">Multi LLM-Based System
</h1>
</p>

A system that compares multiple Large Language Models (LLMs), generates insightful questions, and ranks their responses using an AI judge.

<p align="center">Core Technologies
</p>
<p align="center">
    <img src="https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white" alt="Python 3.12+">
    <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebook">
</p>

<p align="center"> LLM Providers
</p>

<p align="center">
    <img src="https://img.shields.io/badge/OpenAI-GPT--4o-412991?logo=openai&logoColor=white" alt="OpenAI GPT-4o">
    <img src="https://img.shields.io/badge/Google-Gemini--2.5-4285F4?logo=google&logoColor=white" alt="Google Gemini 2.5">
    <img src="https://img.shields.io/badge/Groq-Llama%203.3-00A98F?logo=groq&logoColor=white" alt="Groq Llama 3.3">
    <img src="https://img.shields.io/badge/Ollama-Local%20Models-FF6C37?logo=ollama&logoColor=white" alt="Ollama Local Models">
</p>
<p align="center"> Core Libraries
</p>

<p align="center">
    <img src="https://img.shields.io/badge/OpenAI--SDK-1.0+-412991?logo=openai&logoColor=white" alt="OpenAI SDK">
    <img src="https://img.shields.io/badge/Python--dotenv-1.0+-ECD53F?logo=.env&logoColor=black" alt="python-dotenv">
    <img src="https://img.shields.io/badge/IPython-Display-F37626?logo=ipython&logoColor=white" alt="IPython Display">
</p>

## Overview

This project implements a multi-LLM evaluation framework that:

- Generates challenging questions using GPT-4o-mini
- Queries multiple LLMs with the same question
- Collects and formats responses for comparison
- Uses an AI judge to rank responses based on quality
- Presents results in a clear, structured format

## Features

- Multi-Provider Integration: Supports OpenAI, Google Gemini, Groq, and Ollama
- Automated Question Generation: Creates nuanced evaluation questions automatically
- AI-Powered Judging: Uses GPT-4o-mini to objectively rank responses
- Structured Output: JSON-based results for easy programmatic use
- Local Model Support: Integration with Ollama for local hosting
- Comparative Analysis: Side-by-side response comparison


## Installation & Setup

### Prerequisites

- Python 3.8+
- API keys for OpenAI, Google AI, and Groq
- Ollama installed (for local models)

### Create a virtual environment and install dependencies

Using `venv`:
```bash
python3 -m venv .llmvenv
source .llmvenv/bin/activate
```
### Install requirements

```bash
pip install -r requirements.txt
```

### Create .env file for all the API keys

```bash
OPENAI_API_KEY=your_openai_api_key_here
GOOGLE_API_KEY=your_google_api_key_here
GROQ_API_KEY=your_groq_api_key_here
```

### Ollama Setup (Local Models)

- Install Ollama from https://ollama.com
- Start the service: ollama serve
- Pull models: ```bash ollama pull <model_name>```
- Verify installation: Visit http://localhost:11434

