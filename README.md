# ShadowFox-AI-Engineer-Tasks
ShadowFox AI Engineer Internship tasks covering Beginner student utility, Intermediate document Q&amp;A RAG (FAISS &amp; Gemini), and Advanced agentic RAG workflows.
# Document-Based Q&A Assistant (Intermediate RAG)

A Retrieval-Augmented Generation (RAG) web application built for the **ShadowFox AI Engineer Internship (Intermediate Level)**. It lets users upload PDF or `.txt` documents and ask questions strictly grounded in the uploaded content.

## Features
- **Multi-File Upload & Extraction:** Extracts text from PDF and TXT files (with page and source markers for PDFs).
- **Smart Chunking:** Uses `RecursiveCharacterTextSplitter` (`chunk_size=800`, `chunk_overlap=150`) to preserve context across chunk boundaries.
- **Embeddings & Vector Search:** Generates embeddings with `all-MiniLM-L6-v2` and indexes them in `FAISS` for fast similarity retrieval.
- **Grounded Answers & Source Visibility:** Uses Gemini (`gemini-2.5-flash`) with a strict system prompt and low temperature (`0.1`) to reduce hallucinations, while showing the top retrieved chunks in the UI.
- **Input & Error Validation:** Handles empty queries, missing API keys, unreadable/scanned PDFs, and API errors gracefully.

## Project Structure
```text
02-intermediate-doc-qa-rag/
├── app.py
├── rag_pipeline.py
├── requirements.txt
└── README.md
