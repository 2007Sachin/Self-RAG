# Self-RAG

Self RAG
Concept : The model self-evaluates its retrieval and generation process using internal reflection.
Steps :
Retrieve documents and generate an answer.
Use a custom prompt to ask the model to check if the retrieved documents are relevant (e.g., via [Relevant] or [Irrelevant] tokens).
If irrelevant, re-retrieve or adjust the answer.
Use Case : Enhances robustness by allowing the model to critically assess its own process
