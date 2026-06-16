# RAG (Retrieval-Augmented Generation)

A powerful Retrieval-Augmented Generation system that combines document loading, vector embeddings, and LLM integration to create intelligent search and summarization capabilities.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Folder Structure](#folder-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project Structure Details](#project-structure-details)
- [Key Dependencies](#key-dependencies)
- [License](#license)

---

## 🎯 Project Overview

This RAG system is designed to:
- Load and process documents from various formats (PDF, text, etc.)
- Generate vector embeddings using sentence transformers
- Store embeddings in a FAISS vector database for efficient retrieval
- Retrieve relevant documents based on semantic similarity
- Generate summaries and answers using a large language model (LLM)

The system leverages **LangChain** for orchestration, **FAISS** for vector storage, and **Groq LLM** for generation tasks.

---

## ✨ Features

- **Multi-Format Document Support**: Load PDFs and other document types
- **Semantic Search**: Find relevant documents using vector similarity
- **Vector Embeddings**: Generate embeddings using sentence transformers
- **Efficient Storage**: FAISS vector database for fast retrieval
- **LLM Integration**: Groq API integration for intelligent summarization
- **Configurable Search**: Adjustable top-k retrieval parameters
- **Jupyter Notebooks**: Exploratory analysis and experimentation notebooks

---

## 📁 Folder Structure

```
RAG/
├── data/                          # Input data directory
│   └── [Your documents here]      # Place PDF, text files, etc.
├── notebook/                      # Jupyter notebooks for exploration
│   └── [Experimental notebooks]
├── src/                           # Source code directory
│   ├── data_loader.py            # Document loading utilities
│   ├── vectorstore.py            # FAISS vector store management
│   ├── search.py                 # RAG search and summarization
│   └── [Other utility modules]
├── faiss_store/                   # FAISS index storage
│   └── [Generated vector indices]
├── main.py                        # Main entry point
├── requirements.txt               # Python dependencies
├── pyproject.toml                 # Project configuration
├── .python-version                # Python version specification
├── .gitignore                     # Git ignore rules
├── uv.lock                        # Dependency lock file (uv)
└── README.md                      # This file
```

### Directory Details

| Directory | Purpose |
|-----------|---------|
| `data/` | Store your documents (PDFs, text files, etc.) to be indexed |
| `notebook/` | Jupyter notebooks for experimentation and analysis |
| `src/` | Core application modules (document loading, vector storage, search) |
| `faiss_store/` | FAISS index files for vector database persistence |

---

## 📋 Prerequisites

- **Python**: >= 3.14 (as specified in `pyproject.toml`)
- **pip** or **uv** (UV is recommended for faster dependency resolution)
- **Environment Variables**: Groq API key for LLM integration
- **System Requirements**: Minimum 2GB RAM recommended

---

## 🚀 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/maheshdasarwad/RAG.git
cd RAG
```

### Step 2: Set Up Virtual Environment

Using **UV** (recommended):

```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

Or using **venv**:

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Step 3: Install Dependencies

Using **UV**:

```bash
uv add -r requirements.txt
```

Or using **pip**:

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key_here
```

To get a Groq API key:
1. Visit [Groq Cloud](https://console.groq.com)
2. Sign up or log in
3. Create an API key
4. Copy it to your `.env` file

---

## 🎬 Quick Start

### Basic Usage

1. **Place your documents** in the `data/` directory
2. **Run the main script**:

```bash
python main.py
```

### Example Workflow

```python
from src.data_loader import load_all_documents
from src.vectorstore import FaissVectorStore
from src.search import RAGSearch

# Load documents
docs = load_all_documents("data")

# Initialize vector store
store = FaissVectorStore("faiss_store")

# Build index (first time only)
# store.build_from_documents(docs)

# Load existing index
store.load()

# Create RAG search instance
rag_search = RAGSearch()

# Search and get summary
query = "What is attention mechanism?"
summary = rag_search.search_and_summarize(query, top_k=3)
print("Summary:", summary)
```

---

## 💡 Usage

### Loading Documents

```python
from src.data_loader import load_all_documents

documents = load_all_documents("data")
print(f"Loaded {len(documents)} documents")
```

### Building Vector Store

```python
from src.vectorstore import FaissVectorStore

store = FaissVectorStore("faiss_store")
store.build_from_documents(documents)  # Build index from documents
store.save()  # Persist to disk
```

### Searching Documents

```python
from src.search import RAGSearch

rag = RAGSearch()
results = rag.search_and_summarize(
    query="Your search query here",
    top_k=5  # Number of top results to retrieve
)
print(results)
```

---

## ⚙️ Configuration

### Key Dependencies & Their Roles

| Package | Purpose |
|---------|---------|
| `langchain` | Orchestration framework for RAG workflows |
| `langchain-community` | Community integrations and tools |
| `langchain-groq` | Groq LLM integration |
| `sentence-transformers` | Generate embeddings for documents |
| `faiss-cpu` | Vector database for similarity search |
| `pypdf` / `pymupdf` | PDF document processing |
| `python-dotenv` | Environment variable management |

### Environment Setup

Ensure your `.env` file contains:

```env
GROQ_API_KEY=your_api_key_here
```

### Customization

Modify `main.py` to adjust:
- **top_k**: Number of documents to retrieve
- **Query**: Change the search query
- **Data path**: Specify custom data directory

---

## 📚 Project Structure Details

### `src/data_loader.py`
Handles document loading and preprocessing:
- Load PDFs using PyPDF and PyMuPDF
- Extract text from various formats
- Chunk documents for processing

### `src/vectorstore.py`
Manages FAISS vector database:
- Build indexes from documents
- Load/save vector stores
- Query embeddings efficiently

### `src/search.py`
RAG search and summarization:
- Retrieve relevant documents
- Generate summaries using LLM
- Combine retrieval with generation

---

## 🔧 Key Dependencies

All dependencies are listed in `requirements.txt` and `pyproject.toml`:

**Core LangChain Stack:**
- `langchain` - Core framework
- `langchain-core` - Core primitives
- `langchain-community` - Community tools
- `langchain-groq` - Groq LLM integration

**Document Processing:**
- `pypdf` - PDF handling
- `pymupdf` - Advanced PDF operations

**Vector Embeddings:**
- `sentence-transformers` - Embedding generation
- `faiss-cpu` - Vector storage and search
- `chromadb` - Alternative vector database

**Environment:**
- `python-dotenv` - Load environment variables
- `ipykernel` - Jupyter notebook support

---

## 📝 Notes

- First run: Build and save the FAISS index using `store.build_from_documents(docs)`
- Subsequent runs: Load the index using `store.load()` for faster startup
- Adjust `top_k` parameter to control retrieval count (default: 3)
- API calls to Groq LLM may incur costs based on usage

---

## 🐛 Troubleshooting

### Missing Dependencies
```bash
pip install -r requirements.txt
```

### API Key Issues
- Verify `.env` file exists in root directory
- Check `GROQ_API_KEY` is set correctly
- Ensure no spaces or quotes around the key

### Vector Store Issues
- Delete `faiss_store/` directory and rebuild
- Check documents exist in `data/` directory

### Slow Performance
- Use `faiss-gpu` instead of `faiss-cpu` if GPU available
- Reduce document count for testing
- Increase `top_k` carefully to avoid slowdown

---

## 📞 Support

For issues or questions:
1. Check the troubleshooting section
2. Review Jupyter notebooks for examples
3. Visit [LangChain Documentation](https://python.langchain.com/)
4. Check [FAISS Documentation](https://github.com/facebookresearch/faiss)

---

## 📄 License

This project is open-source. Please check the LICENSE file for details.

---

## 🚀 Next Steps

1. Place your documents in `data/`
2. Configure your Groq API key in `.env`
3. Run `python main.py`
4. Explore notebooks for advanced usage
5. Customize `main.py` for your use case

Happy retrieval-augmented generating! 🎉
