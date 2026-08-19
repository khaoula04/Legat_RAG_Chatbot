**Legal RAG System — Notebook Version**
---

Prototype of a legal question-answering system built with RAG, running entirely locally.

**What it does**
---

Ask any question about EU law and get an answer grounded in official EUR-Lex legal texts, with the exact article cited as source.

**How it works**
---
Loads official EU legal documents (GDPR, AI Act, DSA, Consumer Rights, Working Time Directive) from EUR-Lex PDFs
Splits each document article by article and encodes them as semantic vectors
When a question is asked, finds the 3 most relevant articles using ChromaDB
Sends the question + articles to Phi-3 (running locally via Ollama) which generates a cited answer

**Stack**
---
PyMuPDF — PDF extraction
sentence-transformers — semantic embeddings
ChromaDB — persistent vector database
Phi-3 via Ollama — local answer generation
Gradio — web interface

**Setup**
---
bash
pip install pymupdf sentence-transformers chromadb transformers gradio ollama
ollama pull phi3

Place the EUR-Lex PDFs in the same folder as the notebook, then run all cells in order.

**Note**
---

This notebook is the prototyping version. The production-ready refactored version with modular architecture is available in the main project.
