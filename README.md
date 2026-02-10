# lets-play
👷 We are going to have some fun here~ 🧪 Experimental repos use at your own risk ! 🫣
## Your "north star" (the FIT approach)

### 1) Security first
We treat automation like a production system:
- least privilege by default
- approvals for sensitive actions
- logging + auditability from day one

### 2) Practical wins
We ship automation in small, safe steps — each step is usable and measurable.

### 3) Human-in-the-loop
Automation amplifies your team, but **people stay responsible** for decisions.

### 4) Confident handoff
Clear documentation and repeatable procedures so systems do not become "tribal knowledge."

---

## Core Solutions
FIT Knowledge Core

## Pinecone AI Assistant Flow
```mermaid
flowchart TD
    subgraph Client
        U["Website Visitor / User"]
    end
    subgraph FIT Assistant
        AI["AI Agent (n8n)"]
        PC["Pinecone Assistant Endpoint"]
    end
    subgraph Storage
        IDX["Pinecone Index (Managed)"]
    end

    U -->|Ask a question| AI
    AI -->|Retrieval request| PC
    PC -->|Retrieves relevant context| IDX
    PC -->|Answer + Citations| AI
    AI -->|Show answer| U
```
