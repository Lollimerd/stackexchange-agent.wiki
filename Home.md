Welcome to the stackexchange-agent wiki!

# StackExchange GraphRAG Agent — Project Wiki

> Complete technical documentation for the StackExchange GraphRAG Agent project

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Models & Configuration](#models--configuration)
4. [Data Layer](#data-layer)
5. [GraphRAG Pipeline](#graphrag-pipeline)
6. [Agent System](#agent-system)
7. [Frontend Components](#frontend-components)
8. [API Reference](#api-reference)
9. [Development Guide](#development-guide)
10. [Troubleshooting](#troubleshooting)

---

## Overview

### What Is This?

StackExchange GraphRAG Agent is a **private, locally-hosted RAG (Retrieval-Augmented Generation)** system that answers technical questions by querying a Neo4j knowledge graph populated with StackExchange data. Unlike simple vector search, it uses **graph traversal** to retrieve interconnected context (questions, answers, users, tags) and generates responses with visible reasoning.

### Key Characteristics

| Feature | Description |
|---------|-------------|
| **Privacy** | 100% local — models run via Ollama, data stays in Neo4j |
| **Graph-First** | Uses Neo4j relationships, not just vector similarity |
| **Streaming** | Real-time token-by-token responses via SSE |
| **Transparent** | Agent thoughts displayed separately from final answer |
| **Multi-Modal** | Generates Mermaid diagrams for complex explanations |

### Tech Stack Summary

| Component | Technology Stack |
| :--- | :--- |
| **Frontend** | Streamlit (multi-page app with chat, explorer) |
| **Backend** | FastAPI + LangChain Agents |
| **Database** | Neo4j 5.x (Graph + Vector indexes + Full-text) |
| **LLM** | Ollama (`qwen3.5:4b`, `snowflake-arctic-embed2`) |
| **Infra** | Docker Compose (4 services) |

---

## Architecture

### System Diagram

```mermaid
graph TB
    subgraph User Layer
        U[User Browser] --> Streamlit
    end
    
    subgraph Frontend [Streamlit Frontend :8510]
        Streamlit[Main Chat UI]
        Loader[Data Loader Page]
        Explorer[Graph Explorer Page]
        Dashboard[Analytics Dashboard]
    end
    
    subgraph Backend [FastAPI Backend :8000]
        API[API Endpoints]
        Agent[GraphRAG Agent]
        Tools[graph_rag_tool]
        Retriever[Ensemble Retriever]
        Reranker[BGE Reranker]
        Memory[Session Memory]
    end
    
    subgraph Data Layer
        Neo4j[(Neo4j Graph DB<br/>:7474, :7687)]
        Ollama[Ollama LLM<br/>:11430]
        SE[Stack Exchange API]
    end
    
    Streamlit <-->|SSE Stream| API
    API --> Agent
    Agent --> Tools
    Tools --> Retriever
    Retriever --> Reranker
    Reranker --> Agent
    Agent --> Memory
    Retriever <--> Neo4j
    Agent --> Ollama
    Loader -.->|Import| SE
    Loader --> API
    Explorer --> Neo4j
    Dashboard --> Neo4j
```
| Service | Port(s) | Purpose |
| :--- | :--- | :--- |
| **Streamlit** | `8510` | Web UI |
| **FastAPI** | `8000` | REST API + SSE streaming |
| **Neo4j** | `7474` (HTTP), `7687` (Bolt) | Graph database |
| **Ollama** | `11430` | LLM inference |

Data Flow: Question → Answer

1. User submits question via Streamlit  
         ↓
2. FastAPI receives request, saves to session memory  
         ↓
3. Agent invokes graph_rag_tool  
         ↓
4. Ensemble Retriever searches 4 vector indexes (Question, Answer, User, Tag)  
         ↓
5. Custom Cypher query traverses graph to fetch rich context  
         ↓
6. BGE reranker filters to top 10 most relevant documents  
         ↓
7. Context + history formatted into prompt  
         ↓
8. Topic analysis middleware checks continuity  
         ↓
9. qwen3.5:4b generates response with reasoning  
         ↓
10. Mermaid middleware validates/fixes diagrams  
         ↓
11. Streamed response sent via SSE, thoughts separated  
         ↓
12. Response saved to Neo4j session memory  