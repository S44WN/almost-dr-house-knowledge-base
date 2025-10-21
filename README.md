# Medical Report Analysis RAG App

**A complete Retrieval-Augmented Generation (RAG) pipeline built with Next.js, LangChain, Transformers.js, and Pinecone.**

This application ingests PDF and text files (like medical reports, research papers, etc.), generates **local embeddings** using a Hugging Face model, and stores them in a **Pinecone vector database**.  
It features **live upload progress streaming**, **batch processing for performance**, and a clean **Next.js frontend** to manage document ingestion.

---

## 🧩 Overview

This project demonstrates how to build an **AI-powered document ingestion system** that can transform static medical PDFs or text files into **semantic embeddings** stored in a **vector database**.

Once uploaded, the vectors can be queried later using LLMs to **analyze, summarize, or explain medical data** — forming the backbone of a RAG (Retrieval Augmented Generation) system.

---

## 🚀 Features

✅ Upload and index PDFs & text documents  
✅ Generate embeddings **locally** using Hugging Face model  
✅ Chunk large documents efficiently via LangChain  
✅ Batch processing to optimize embedding & upsert speed  
✅ Stream live upload progress to client via `ReadableStream`  
✅ Store vectors and metadata in **Pinecone** (with namespaces)  
✅ Fetch file list dynamically  
✅ Ready to extend into a full **Q&A RAG app**

---

## 🏗️ Architecture

```text
📂 /documents
     ├── report.pdf
     └── notes.txt

[Frontend (Next.js)]             [Backend (Next.js API Routes)]
┌─────────────────────┐           ┌─────────────────────────────┐
│ Upload Form         │   POST    │ /api/updateDatabase         │
│ Progress Bar        │──────────▶│ Streams progress updates    │
│ File List Refresh   │           │ Uses LangChain loaders      │
└─────────────────────┘           │ Embeds via Transformers.js  │
                                 │ Upserts batches to Pinecone │
                                 │ Sends live % to client      │
                                 └─────────────────────────────┘
                                             │
                                             ▼
                                      🧠 Pinecone Vector DB
```

---

## 🛠️ Tech Stack

- Frontend - Next.js 14 (React, TypeScript) UI - TailwindCSS, ShadCN/UI, Lucide Icons

- Backend - Next.js API Routes (Node runtime)
- Document Processing - LangChain (JS), pdf-parse

- Embeddings - Transformers.js (ONNX runtime)

- Vector Database - Pinecone

- Streaming - HTTP Chunked NDJSON

- Language Model For Feature extraction - mixedbread-ai/mxbai-embed-large-v1 (for RAG queries)

## Demo image -

![Demo Image](/demo.png)
