RAG Evaluation Harness

A systematic evaluation framework for Retrieval-Augmented Generation (RAG) systems.

RAG Evaluation Harness is an end-to-end experimentation project designed to evaluate and understand the performance of a RAG pipeline. It combines semantic retrieval, cross-encoder reranking, grounded LLM generation, and automated evaluation using golden datasets.

Rather than treating a generated answer as automatically correct, the project focuses on examining the individual stages of retrieval and generation and measuring their quality through repeatable evaluation runs.


How It Works

1. Document Ingestion

The system loads course transcripts in WebVTT (.vtt) format, removes timestamps, and converts the content into LangChain documents.

Documents are split into manageable chunks using RecursiveCharacterTextSplitter.

Chunk size: 1,000 characters

Chunk overlap: 150 characters

2. Embedding and Storage

Each chunk is converted into a vector using:

sentence-transformers/all-MiniLM-L6-v2

The resulting embeddings are stored in ChromaDB for persistent vector retrieval.

3. Retrieval and Reranking

The retrieval pipeline follows two stages:

Initial Retrieval: ChromaDB retrieves the top fetch_k semantically relevant candidates.

Reranking: A cross-encoder evaluates query-document pairs and ranks them by relevance.

The highest-ranked top_k chunks are passed to the generation model.

4. Grounded Answer Generation

The selected context and user query are passed to GPT-OSS-120B through Groq.

The generation prompt enforces context-grounded responses and instructs the model to abstain when the supplied material does not contain sufficient information.

The generator supports both standard and streaming responses.

5. Evaluation

The evaluation layer uses golden datasets containing reference test cases to assess the RAG system.

DeepEval provides the evaluation infrastructure, allowing different test cases and metrics to be executed against generated responses.

The objective is to identify weaknesses in retrieval and generation rather than relying solely on subjective answer quality.
