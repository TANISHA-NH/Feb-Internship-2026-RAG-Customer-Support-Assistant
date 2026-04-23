# Feb-Internship-2026-RAG-Customer-Support-Assistant

This project is a RAG-based Customer Support Assistant built using LangGraph, ChromaDB, and HuggingFace embeddings.

The system reads a PDF knowledge base, retrieves relevant information using embeddings, and generates answers based on context. It also includes routing logic and escalation to a human when needed.

Features

PDF-based knowledge retrieval
Semantic search using embeddings
ChromaDB vector storage
LangGraph workflow implementation
Intent-based response handling
Human-in-the-loop escalation

Tech Stack

Python
LangChain
LangGraph
ChromaDB
HuggingFace Embeddings

How to Run

Install required libraries
Upload the data.pdf file
Run the notebook
Execute queries using:
app.invoke({"query": "your question"})

Example Queries

how to return product
refund policy
app crash fix
I am angry
talk to human
