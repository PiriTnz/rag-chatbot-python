# RAG Chatbot — Local LLM with Retrieval-Augmented Generation

> **Python · Ollama · ChromaDB · Mistral · LLaMA · Phi · RAG pipeline**

A lightweight **Retrieval-Augmented Generation (RAG)** chatbot that answers questions from your own documents using a local LLM via [Ollama](https://ollama.ai). No API key needed — runs fully offline.

---

## How it works

```
Your question
      │
      ▼
┌─────────────────┐
│   ChromaDB      │  semantic search over your documents
│  (vector store) │  → finds most relevant chunks
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Ollama (LLM)   │  Mistral / LLaMA3 / Phi3
│  local model    │  → generates answer from context
└────────┬────────┘
         │
         ▼
     Answer
```

1. Loads `.txt` files from the `documents/` folder
2. Splits them into chunks and stores embeddings in **ChromaDB**
3. On each question, retrieves the most relevant chunks
4. Sends context + question to a **local LLM** via Ollama
5. Returns a grounded, context-aware answer

---

## Features

| Feature | Detail |
|---|---|
| **100% local** | No API key, no internet required |
| **Multi-model** | Mistral, LLaMA3, Phi3 — change one line |
| **Any documents** | Drop `.txt` files into `documents/` |
| **Semantic search** | ChromaDB + MiniLM embeddings |
| **RAG pipeline** | Retrieval → Augmentation → Generation |

---

## Requirements

- Python 3.9+
- [Ollama](https://ollama.ai/download) installed and running

---

## Quick start

```bash
# 1. Clone
git clone https://github.com/PiriTnz/rag-chatbot-python.git
cd rag-chatbot-python

# 2. Install dependencies
pip install ollama chromadb

# 3. Pull a model
ollama pull mistral

# 4. Add your documents
# → drop .txt files into documents/

# 5. Run
python3 rag_chatbot.py
```

---

## Usage

```
Loading documents...
Loaded 1 chunks.
Building vector store...
Ready! Type your question (or 'quit' to exit)

You: How many constraints should a production plan consider?
Bot: A production plan should consider three main constraints:
     CIAs Capacity, Rgpts Capacity, and Market Volume...

You: quit
```

---

## Project structure

```
rag-chatbot-python/
├── rag_chatbot.py      # main RAG pipeline
├── documents/
│   └── sample.txt      # your knowledge base
└── README.md
```

---

## Change the model

Open `rag_chatbot.py` and change line 4:

```python
MODEL = "mistral"   # or "llama3" or "phi3"
```

---

## Skills demonstrated

`RAG Pipeline` · `LLM Integration` · `Vector Search` · `ChromaDB` · `Ollama API` · `Prompt Engineering` · `Python` · `NLP`

---

## Author

**Tanaz Piriaei** — Ingénieure IA Logicielle  
M2 Informatique — Données, Intelligence & Systèmes Intelligents  
Université Claude Bernard Lyon 1  
[LinkedIn](https://linkedin.com/in/tanaz-piriaei-b34b512a6) · [GitHub](https://github.com/PiriTnz)
