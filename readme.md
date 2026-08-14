# Module 3 — Support Assistant (`/support_assistant`)

## Overview
This service provides an offline-first RAG customer support assistant for Zepto policies. Built with LangGraph, ChromaDB, Sentence-Transformers, and FastAPI, it routes incoming queries, retrieves relevant policy documents, and delivers structured, schema-validated JSON responses.

---

## Running the Service

### 1. Local Python Run
```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 7860