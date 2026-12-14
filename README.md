# Teckman AI Agent – RAG Assistant

An intelligent AI assistant developed as an AI Engineer technical assessment. It combines Retrieval-Augmented Generation (RAG) with an AI Agent capable of using business tools.

## Features
- PDF document ingestion and semantic search.
- Vector storage and retrieval using Qdrant.
- Source-grounded answers with document and page references.
- Gemini-powered LLM integration.
- LangChain Agent running on LangGraph.
- Tool calling for inventory, rental calculations, and service tickets.
- Human approval before executing service-ticket creation.
- Conversation memory and follow-up questions.
- FastAPI backend and React frontend.

## Tech Stack
Python, FastAPI, React, Gemini API, LangChain, LangGraph, Qdrant, Sentence Transformers, PyMuPDF, SQLite.

## Getting Started
1. Open the Jupyter Notebook in Google Colab.
2. Configure the required API credentials:
   - GEMINI_API_KEY
   - QDRANT_URL
   - QDRANT_API_KEY
3. Run the notebook cells in order.
4. Follow the notebook instructions to build and launch the application.

## Project Data
The included knowledge base contains fictional demonstration data for equipment, inventory, rental prices, and service tickets. It is intended for testing and evaluation, not real business transactions.

## Purpose
Demonstrate practical AI Engineering skills in RAG pipelines, vector databases, LLM integration, agentic workflows, tool calling, and human-in-the-loop systems.
