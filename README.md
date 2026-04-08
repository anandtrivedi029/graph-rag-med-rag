# Medical GraphRAG: Relationship-Aware Retrieval

This repository implements a **Medical GraphRAG (Retrieval-Augmented Generation)** system. Unlike standard RAG which relies solely on vector similarity, this implementation uses a **Knowledge Graph** to capture intricate relationships between medical entities (symptoms, diseases, treatments) to provide deeper, more accurate medical reasoning.

## 🧠 Architecture

The core of this project is the transition from linear text retrieval to graph-based traversal. By structuring medical data as a graph, the system can perform multi-hop reasoning, connecting disparate pieces of information that traditional RAG might miss.

![GraphRAG Architecture](medrag-arch.png)
*Architecture showing the integration of Graph Indexing with Large Language Models for enhanced medical context.*

## ✨ Key Features

* **Knowledge Graph Extraction**: Automated extraction of medical entities and their semantic relationships.
* **Graph-Based Retrieval**: Uses structured traversal to gather context, ensuring the LLM understands the "why" behind medical connections.
* **Medical Domain Alignment**: Specifically designed to handle the complexity and terminology of healthcare datasets.
* **Interactive UI**: Includes a built-in **Gradio interface** for real-time querying and visualization of the retrieval process.

## 🛠️ Tech Stack

* **Frameworks**: LlamaIndex / LangChain (for Graph Indexing and Orchestration)
* **LLM**: Integrated via high-performance API providers (e.g., Groq, OpenAI)
* **Interface**: Gradio
* **Environment**: Python 3.x, Jupyter/Colab

## 🚀 Getting Started

### Prerequisites
Ensure you have your API keys ready (e.g., Groq or OpenAI) as required by the notebook.

### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/anandtrivedi029/graph-rag-med-rag.git](https://github.com/anandtrivedi029/graph-rag-med-rag.git)
   cd graph-rag-med-rag
