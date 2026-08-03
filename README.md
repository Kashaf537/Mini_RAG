# RAG Pipeline: Chat with Your PDF (Attention Is All You Need)

This project implements a lightweight **Retrieval-Augmented Generation (RAG)** pipeline using Python, LlamaIndex, and Google Gemini. It allows an AI model to answer questions strictly based on a provided custom document (in this case, the landmark research paper *"Attention Is All You Need"*) rather than relying on its pre-trained parametric memory.

---

## 🚀 Features
* **Document Ingestion & Parsing:** Automatically reads and chunks PDF documents page-by-page.
* **Local Embeddings:** Utilizes Hugging Face (`all-MiniLM-L6-v2`) running locally on CPU to generate vector embeddings, avoiding API rate limits.
* **Vector Search Indexing:** Uses LlamaIndex's `VectorStoreIndex` for efficient semantic search.
* **Grounded Generation:** Integrates with Google Gemini (`gemini-2.5-flash`) via API to generate precise, factually accurate answers.

---

## 🛠️ Tech Stack & Concepts Covered
* **Framework:** LlamaIndex
* **LLM:** Google Gemini (`gemini-2.5-flash`)
* **Embeddings:** Hugging Face Sentence Transformers
* **Concepts:** RAG, Vector Search, Text Chunking, Context Grounding, Hallucination Prevention

---

## ⚙️ Setup and Installation Instructions

1. **Open Google Colab:** Create a new notebook.
2. **Add API Key:** Store your Google AI Studio API key in Colab Secrets under the name `GEMINI_API_KEY`.
3. **Install Dependencies:**
   ```bash
   pip install llama-index llama-index-llms-google-genai llama-index-embeddings-huggingface sentence-transformers pypdf nest-asyncio -q
