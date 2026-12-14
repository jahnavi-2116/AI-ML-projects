# Multi-Agent RAG Pipeline

**Goal:** show how several agents can share context to answer a question, using only free models.

**Steps:** split documents with LangChain, embedded them with HuggingFace embeddings into a Chroma vector store, and built three agents in the style of CrewAI: a research agent that retrieves documents, a planner agent that outlines the answer, and a writer agent that generates it with Flan-T5. A shared context object passes state between agents, and a Gradio app runs the pipeline.
