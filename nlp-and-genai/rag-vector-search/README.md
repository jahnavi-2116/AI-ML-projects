# Semantic Search with ChromaDB

**Goal:** build the retrieval half of a retrieval-augmented generation (RAG) system.

**Steps:** embedded documents with the `all-MiniLM-L6-v2` sentence-transformers model, stored them in a persistent ChromaDB collection, and answered questions by nearest-neighbor search. Extended it to uploaded PDFs, extracting text with PyMuPDF and adding the embeddings to the collection.
