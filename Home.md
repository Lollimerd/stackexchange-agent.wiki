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

### Service Ports
| Service | Port(s) | Purpose |
| :--- | :--- | :--- |
| **Streamlit** | `8510` | Web UI |
| **FastAPI** | `8000` | REST API + SSE streaming |
| **Neo4j** | `7474` (HTTP), `7687` (Bolt) | Graph database |
| **Ollama** | `11430` | LLM inference |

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

# Models & Configuration

## Active Models

| Model | Purpose | Context | Parameters |
| :--- | :--- | :--- | :--- |
| `qwen3.5:4b` | Main chat & reasoning | 128K | `temp=0.7`, `top_p=0.5`, `top_k=10` |
| `qwen3.5:0.8b` | Chat history summarization | 40K | Default |
| `snowflake-arctic-embed2` | Document embeddings | 8K | 768 dimensions |
| `BAAI/bge-reranker-base` | Cross-encoder reranking | N/A | GPU-accelerated |

## Model Configuration (backend/setup/init_config.py)

```python
def answer_LLM():
    """Main model for RAG agent"""
    return ChatOllama(
        model="qwen3.5:4b",
        base_url=OLLAMA_BASE_URL,
        num_ctx=131072,      # 128K context window
        num_predict=16384,   # Max output tokens
        temperature=0.7,     # Balance creativity/precision
        repeat_penalty=1.5,  # Discourage repetition
        top_p=0.5,           # Nucleus sampling (focused)
        top_k=10,            # Limited candidate pool
        reasoning=True,      # Enable reasoning traces
    )
```

### Why These Models?
- qwen3.5:4b: Best balance of speed/quality for local deployment; native reasoning support.
- snowflake-arctic-embed2: Strong performance on technical text, efficient embedding generation.
- BGE reranker: Industry-standard cross-encoder for high-precision reranking.

# Data Layer

## Neo4j Schema

### Node Labels

| Label | Key Properties | Description |
| :--- | :--- | :--- |
| **Question** | `id`, `title`, `body`, `score`, `creation_date`, `embedding` | StackExchange questions |
| **Answer** | `id`, `body`, `score`, `is_accepted`, `creation_date`, `embedding` | Answers to questions |
| **User** | `id`, `display_name`, `reputation` | Question askers & answer providers |
| **Tag** | `name` | Topic tags (e.g., python, neo4j) |
| **Session** | `id`, `topic`, `created_at` | Chat session metadata |
| **Message** | `content`, `type`, `thought`, `created_at` | Individual chat messages |
| **ImportLog** | `id`, `timestamp`, `total_questions`, `tags_list` | Import session tracking |

### Relationships

```cypher
(:User)-[:ASKED]->(:Question)
(:Question)<-[:ANSWERS]-(:Answer)
(:Question)-[:TAGGED]->(:Tag)
(:Answer)<-[:PROVIDED]-(:User)
(:AppUser)-[:HAS_SESSION]->(:Session)
(:Session)-[:HAS_MESSAGE]->(:Message)
(:Session)-[:LAST_MESSAGE]->(:Message)
(:Message)-[:NEXT]->(:Message) // Linked list for ordering
```

### Constraints (Auto-created on startup)

```cypher
CREATE CONSTRAINT question_id IF NOT EXISTS FOR (q:Question) REQUIRE (q.id) IS UNIQUE
CREATE CONSTRAINT answer_id   IF NOT EXISTS FOR (a:Answer)   REQUIRE (a.id) IS UNIQUE
CREATE CONSTRAINT user_id     IF NOT EXISTS FOR (u:User)     REQUIRE (u.id) IS UNIQUE
CREATE CONSTRAINT tag_name    IF NOT EXISTS FOR (t:Tag)      REQUIRE (t.name) IS UNIQUE
CREATE CONSTRAINT importlog_id IF NOT EXISTS FOR (i:ImportLog) REQUIRE (i.id) IS UNIQUE
CREATE CONSTRAINT session_id  IF NOT EXISTS FOR (s:Session)  REQUIRE (s.id) IS UNIQUE
```