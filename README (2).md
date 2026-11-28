# Hybrid RAG System for Context-Rich Dialogue Generation

A Hybrid Retrieval-Augmented Generation (RAG) system that combines vector-based retrieval using ChromaDB with knowledge graph-based retrieval using Neo4j to generate context-rich responses using local LLMs through Ollama.

## Features

- PDF document processing and text chunking
- Semantic search using ChromaDB
- Knowledge graph retrieval using Neo4j
- Hybrid context fusion
- Local LLM inference using Ollama
- REST APIs using FastAPI
- Evaluation using MLflow

## Tech Stack

Python | LangChain | FastAPI | ChromaDB | Neo4j | Ollama | MLflow

## Architecture

```mermaid
flowchart TD
    A[User Query] --> B[Vector Retrieval - ChromaDB]
    A --> C[Graph Retrieval - Neo4j]
    B --> D[Context Fusion]
    C --> D
    D --> E[Ollama LLM]
    E --> F[Generated Response]
```

## Installation and Setup

### 1. Install prerequisites

- [Python](https://www.python.org/downloads/)
- [Git](https://git-scm.com/)
- [Ollama](https://ollama.com/download)
- Create a [Neo4j Aura](https://console.neo4j.io/) account and database.

Download the Ollama model configured in the project:

```bash
ollama pull <model-name>
```

### 2. Clone the repository

```bash
git clone <repository-url>
cd <project-directory>
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it using Git Bash on Windows:

```bash
source venv/Scripts/activate
```

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

For Linux or macOS:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Neo4j

Configure the Neo4j connection URI, username and password according to the project's configuration. Ensure the configured Ollama model is available locally. Do not commit database credentials to GitHub.

### 6. Run the application

```bash
uvicorn main:app --reload
```

### 7. Access the API documentation

Open Swagger UI in your browser:

[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

Use the available endpoints to upload documents, submit queries and explore the API.

## Research Publication

**A Hybrid Retrieval-Augmented Generation Architecture for Context-Rich Dialogue Generation**

Accepted at MAiTRI 2026 (Springer Nature).
