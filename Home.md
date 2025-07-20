Welcome to the 007 wiki!

---

## Wiki Page Content

You can copy the following into your GitHub repo’s **Wiki** (or GitHub Pages site) for a more navigable doc:

---

### Agentic RAG Wiki

# Agentic RAG

## Overview

Agentic RAG is a modular system combining local LLMs, web crawling, and vector search to answer questions using relevant website data.

## Components

- **Crawl4AI:** Crawls websites and scrapes raw content.
- **Embed Store:** Chunks and embeds scraped content, storing vectors in ChromaDB.
- **Agent:** Queries ChromaDB and feeds context into a local LLM via Ollama for responses.

## Getting Started

### Prerequisites

- Python 3.8+
- Docker (for ChromaDB & Crawl4AI containers)
- Local Ollama LLM server

### Setup

1. Clone repo
2. Create virtual environment & install dependencies
3. Start Crawl4AI, ChromaDB, Ollama servers

### Running

- Use `python run.py` to crawl & embed
- Use `python agent.py` for interactive Q&A

## Configuration

Edit `config.py` for:

- Crawl URLs & depth
- ChromaDB and Ollama endpoints
- Embedding model & chunk size

## Future Work

- Support multi-turn conversations with chat history
- Experiment with Cache-Augmented Generation (CAG)
- Add monitoring and automation

## References

- Crawl4AI: https://docs.crawl4ai.com
- ChromaDB: https://www.trychroma.com
- Ollama: https://ollama.com

---

Would you like me to also generate the **`utils.py` helpers** and split some of the current code for better modularity?
