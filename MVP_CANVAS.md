# MVP Canvas — AI Document Q&A Assistant

## 1. Problem
People with many private documents (articles, policies, briefs) struggle to find and synthesize answers quickly. Searching, reading, and manual summarization is slow and error-prone.

## 2. Target User
Product managers, analysts, and students who maintain large personal or team document collections and need fast, accurate answers grounded in that content.

## 3. Solution
An AI-powered document assistant. Users upload or link their documents, then ask natural-language questions. The app answers strictly from the documents, citing the source chunks.

## 4. AI Feature
- **Retrieval-Augmented Generation (RAG):** documents are chunked, embedded, and stored in a vector index.
- **Grounded answering:** the LLM answers only from retrieved context (OpenAI chat completions).
- **Document summarization:** a "summarize this" capability.

## 5. Unique Value Proposition
Answers are **grounded in the user's own documents** with visible citations, unlike generic chatbots that may hallucinate. Runs locally-first, with a real web UI.

## 6. Key Metrics
- Semantic retrieval accuracy (top-3 hit rate)
- Answer groundedness (citation present rate)
- Time-to-first-answer
- Active users / questions answered

## 7. Competitors
| Competitor | Weakness |
|---|---|
| ChatGPT | Not grounded in the user's private documents; may hallucinate |
| NotebookLM | Closed ecosystem, less control over storage |
| Plain keyword search | No natural-language understanding or synthesis |

## 8. MVP Scope (IN)
- Upload documents (text files) with P12n
- Chunking + embeddings + local vector index
- Q&A endpoint with citations
- Web UI (chat + upload) with user accounts

## 9. Future Scope (OUT)
- Multi-user file sharing and version history
- PDF/Office ingestion queues
- Conversation memory and suggestion follow-ups
- Cloud vector DB (Pinecone/Chroma) and usage analytics