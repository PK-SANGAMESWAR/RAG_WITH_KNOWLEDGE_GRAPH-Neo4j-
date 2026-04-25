# RAG with Knowledge Graph using Neo4j and Groq

This repository contains a powerful implementation of **Retrieval-Augmented Generation (RAG)** leveraging **Knowledge Graphs** (Neo4j) and **Large Language Models** (Llama 3 via Groq).

## 🚀 Overview

Traditional RAG systems often rely on vector embeddings which can lose the structured relationships between entities. By using a **Knowledge Graph**, we can preserve and traverse complex relationships, providing more context-aware and accurate responses.

### Key Features
- **Graph Transformation**: Automatically convert unstructured text into structured graph documents.
- **Neo4j Integration**: Utilize AuraDB (Neo4j Cloud) for scalable graph storage.
- **Groq Acceleration**: High-speed inference using Llama 3 models via the Groq API.
- **Hybrid Retrieval**: Combine graph-based retrieval with LLM reasoning.

## 🛠️ Tech Stack
- **Framework**: [LangChain](https://github.com/langchain-ai/langchain)
- **Database**: [Neo4j](https://neo4j.com/)
- **LLM Provider**: [Groq](https://groq.com/)
- **Data Sources**: Wikipedia and custom documents.

## 📋 Prerequisites

- Python 3.8+
- A Neo4j AuraDB instance (or local Neo4j)
- A Groq API Key

## ⚙️ Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/PK-SANGAMESWAR/RAG_WITH_KNOWLEDGE_GRAPH-Neo4j-.git
   cd RAG_WITH_KNOWLEDGE_GRAPH-Neo4j-
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Environment Variables**:
   Create a `.env` file in the root directory and add your credentials:
   ```env
   NEO4J_URI=your_neo4j_uri
   NEO4J_USERNAME=neo4j
   NEO4J_PASSWORD=your_password
   GROQ_API_KEY=your_groq_api_key
   ```

## 📖 Usage

The project includes two main notebooks:
1. `GraphRAG_NEO4J.ipynb`: Basic implementation of Graph-based RAG.
2. `RAG_with_KG.ipynb`: Advanced implementation including Wikipedia data loading and complex graph transformations.

## ⚠️ Security Note
Ensure that your Neo4j credentials and API keys are never committed to version control. This repository uses a `.gitignore` to exclude sensitive files.

## 📜 License
This project is open-source and available under the MIT License.
