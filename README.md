# Self-RAG

Part of a four-step RAG series. Same PDF Q&A pipeline as the baseline, with a prompt that makes the model judge whether the retrieved context is relevant before it answers.

```mermaid
flowchart LR
    P[PDF upload] --> V[(FAISS index)]
    Q[Question] --> R[Top-4 retrieval]
    V --> R --> J{Model tags context<br/>Relevant / Irrelevant}
    J --> A[Answer from relevant context]
```

## How it works

1. PDF chunks are embedded with `all-MiniLM-L6-v2` and stored in FAISS.
2. The top 4 chunks and the question go to a Groq-hosted Llama 3 model.
3. A custom prompt asks the model to label the context `[Relevant]` or `[Irrelevant]` and to adjust its answer when the context does not support it.

**Scope note:** the self-check happens inside a single prompt. There is no separate grading call or re-retrieval loop here; that loop is what [Corrective-RAG](https://github.com/2007Sachin/Corrective-RAG) adds.

| Repo | What changes |
| --- | --- |
| [Simple RAG](https://github.com/2007Sachin/Simple_RAG) | Baseline: one retriever, one pass |
| **Self-RAG** | Prompt-level relevance self-check |
| [Fusion-RAG](https://github.com/2007Sachin/Fusion-RAG) | Keyword (BM25) and vector retrieval combined |
| [Corrective-RAG](https://github.com/2007Sachin/Corrective-RAG) | Relevance check, query rewrite and re-retrieval loop |

## Tech stack

Streamlit · LangChain · FAISS · sentence-transformers · Groq

## Run locally

```bash
pip install -r requirements.txt
echo "GROQ_API_KEY=your_key" > .env   # read by config.py
streamlit run app.py
```

`config.py` also sets `MODEL_NAME` (Groq model, currently `llama3-8b-8192`) and `EMBEDDING_MODEL_NAME` (`sentence-transformers/all-MiniLM-L6-v2`). The key is read from the environment, so it never needs to be written into the code.
