# py-anthropick

A collection of Python notebooks and scripts for learning the Anthropic Claude API.

## Contents

| Folder | Topics |
|--------|--------|
| `Claude_API/` | API basics — requests, chatbot, system prompts, temperature, streaming, output control |
| `Prompt/` | Prompt evaluation (grading by model & code), prompt improvement, caching |
| `Prompt_engineering/` | Prompting techniques and best practices |
| `Tools/` | Tool use, text editor tool, web search |
| `Thinking/` | Extended thinking / chain-of-thought |
| `RAG/` | Retrieval-Augmented Generation — chunking, embeddings |
| `Files/` | File and code execution examples |
| `Images/` | Vision / image input examples |
| `MCP/` | Model Context Protocol projects |

## Setup

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

2. Install dependencies:
   ```bash
   pip install anthropic
   ```

3. Set your API key:
   ```bash
   export ANTHROPIC_API_KEY="your-key-here"
   ```

4. Open any notebook in Jupyter:
   ```bash
   jupyter notebook
   ```
