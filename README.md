RAG-based Q&amp;A Chatbot using SentenceTransformers + T5 on SQuAD dataset
# RAG-Based Q&A Chatbot

A Retrieval-Augmented Generation (RAG) chatbot built using:
- **SentenceTransformers** (paraphrase-MiniLM-L6-v2) for semantic retrieval
- **T5-small** encoder-decoder for answer generation
- **SQuAD dataset** as the knowledge base
- **Gradio** for interactive UI

## How It Works
1. User asks a question
2. System finds the most semantically similar context from SQuAD using cosine similarity
3. T5 generates a natural language answer from the retrieved context

## Tech Stack
`Python` `HuggingFace Transformers` `SentenceTransformers` `Gradio` `PyTorch`
