# Drive PDF RAG Workflow

An automation workflow built with n8n that ingests PDF files from Google Drive, converts them into vector embeddings, stores them in Supabase, and enables AI-powered question answering over the document content.

---

##  Overview

This workflow automatically:

1. Monitors a specific Google Drive folder
2. Detects newly uploaded PDF files
3. Downloads the file
4. Extracts text content from the PDF
5. Generates embeddings using OpenAI
6. Stores document vectors in Supabase
7. Allows users to ask questions about the uploaded documents using a RAG-based AI agent

---

##  Architecture

Google Drive Trigger  
→ Download File  
→ Data Loader (Extract PDF text)  
→ OpenAI Embeddings  
→ Supabase Vector Store  
→ AI Agent (RAG Chat)

---

## Tech Stack

- **n8n** – Workflow automation
- **Google Drive API** – File ingestion
- **OpenAI Embeddings** – Vector generation
- **Supabase (pgvector)** – Vector storage
- **RAG (Retrieval-Augmented Generation)** – Context-aware AI responses

---

##  Use Case

This workflow allows you to:

- Turn static PDF documents into searchable knowledge
- Build a document-based AI assistant
- Automatically update your knowledge base when new files are uploaded

---

##  Requirements

- Google Drive OAuth credentials
- OpenAI API key
- Supabase project with vector-enabled table
- n8n instance

---

##  How It Works

When a new PDF is uploaded to the selected Google Drive folder:

- The workflow triggers automatically
- The document is processed and chunked
- Embeddings are generated
- Content is stored in Supabase
- The AI agent can now answer questions based on that document

