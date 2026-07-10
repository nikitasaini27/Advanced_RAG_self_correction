# Advanced RAG Pipeline

A high-performance Retrieval-Augmented Generation (RAG) system engineered with a hybrid graph-vector architecture. It streamlines specialized document ingestion (PDFs) and provides an interactive Streamlit UI for semantic Q&A.

---

## System Architecture & Workflow



1. **Ingestion & Parsing (`ingest.py`):** Extracts semantic blocks from complex sustainability/energy PDFs.
2. **Hybrid Indexing (`graph_builder.py`):** Structures data into a unified Knowledge Graph and Vector Database.
3. **Execution Logic (`rag_graph.py` & `retriever.py`):** Executes advanced retrieval strategies to feed context-rich prompts to the LLM.
4. **Interface (`app.py`):** Serves the pipeline through a clean, real-time Streamlit web app.

---

## Repository Blueprint

| File / Directory | Description |
| :--- | :--- |
| 📂 `.streamlit/` | Streamlit runtime UI configurations |
| 📂 `data/` | Target domain knowledge base (PDF documents) |
| 📂 `src/` | **Core Pipeline Source Engine:** |
| ├─ 📄 `ingest.py` | Document parser and text chunking logic |
| ├─ 📄 `graph_builder.py` | Graph database and entity relation indexer |
| ├─ 📄 `retriever.py` | Custom multi-stage context retrieval algorithms |
| └─ 📄 `rag_graph.py` | Orchestration logic combining retrieval and LLM generation |
| 📄 `app.py` | Main application entry point (Streamlit UI) |
| 📄 `.gitignore` | Prevents local cache, DBs (`chroma.sqlite3`), and environments from uploading |

---

