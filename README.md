# RAG LangChain Experiments

A learning project exploring document ingestion and vector stores with LangChain.
The current work is in Jupyter notebooks; a complete question-answering pipeline
is not implemented yet.

## Notebooks

- [`document.ipynb`](notebook/document.ipynb) — LangChain document structures and ingestion basics.
- [`pdf_loader.ipynb`](notebook/pdf_loader.ipynb) — PDF loading and vector-store ingestion.

## Tech stack

Python, LangChain, PyMuPDF, PyPDF, ChromaDB, FAISS, and Sentence Transformers.

## Requirements

- Python 3.12 or newer
- [uv](https://docs.astral.sh/uv/)

## Setup

```powershell
uv sync
