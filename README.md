# RAG Evaluation Harness

**A systematic evaluation framework for Retrieval-Augmented Generation (RAG) systems.**

RAG Evaluation Harness is an end-to-end experimentation project designed to evaluate and understand the performance of a RAG pipeline. It combines semantic retrieval, cross-encoder reranking, grounded LLM generation, and automated evaluation using golden datasets.

Rather than treating a generated answer as automatically correct, the project focuses on examining the individual stages of retrieval and generation and measuring their quality through repeatable evaluation runs.

## How It Works

### 1. Document Ingestion

The system loads course transcripts in WebVTT (`.vtt`) format, removes timestamps, and converts the content into LangChain documents.

Documents are split into manageable chunks using `RecursiveCharacterTextSplitter`.

- Chunk size: 1,000 characters
- Chunk overlap: 150 characters

### 2. Embedding and Storage

Each chunk is converted into a vector using:

`sentence-transformers/all-MiniLM-L6-v2`

The resulting embeddings are stored in ChromaDB for persistent vector retrieval.

### 3. Retrieval and Reranking

The retrieval pipeline follows two stages:

1. **Initial Retrieval:** ChromaDB retrieves the top `fetch_k` semantically relevant candidates.
2. **Reranking:** A cross-encoder evaluates query-document pairs and ranks them by relevance.

The highest-ranked `top_k` chunks are passed to the generation model.

### 4. Grounded Answer Generation

The selected context and user query are passed to GPT-OSS-120B through Groq.

The generation prompt enforces context-grounded responses and instructs the model to abstain when the supplied material does not contain sufficient information.

The generator supports both standard and streaming responses.

### 5. Evaluation

The evaluation layer uses golden datasets containing reference test cases to assess the RAG system.

DeepEval provides the evaluation infrastructure, allowing different test cases and metrics to be executed against generated responses.

The objective is to identify weaknesses in retrieval and generation rather than relying solely on subjective answer quality.

## Getting Started

### Prerequisites

- Python 3.11 or higher
- [uv](https://docs.astral.sh/uv/)
- Groq API key

### 1. Clone the repository

```bash
git clone https://github.com/aishik2801/RAG-EVAL-HARNESS.git

cd RAG-EVAL-HARNESS
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key<img width="1859" height="333" alt="Screenshot 2026-12-26 141318" src="https://github.com/user-attachments/assets/b5b1c7b2-21ef-45b3-b453-26c80d864321" />

```

### 4. Add your source documents

Create a `data/` directory and place your course transcript files (`.vtt`) inside it.

The ingestion pipeline uses these files to build the vector database.

### 5. Run the RAG application

```bash
uv run streamlit run src/app.py
```

Open the local Streamlit URL displayed in your terminal.

### 6. Run the Evaluation Harness

Execute the evaluation script locally:

```bash
uv run python eval_aplication.py
```

## Experimenting With Retrieval

The Streamlit interface exposes two important retrieval parameters:
#
| Parameter | Description |
|---|---|
| `fetch_k` | Number of initial candidates retrieved from ChromaDB |
| `top_k` | Number of candidates retained after reranking |

Experimenting with these parameters helps investigate the trade-off between retrieval quality, context size, and response latency.

The application also allows retrieved context to be inspected alongside generated answers.

## Evaluation Philosophy

A RAG system can produce fluent answers while retrieving irrelevant context or generating claims that are unsupported by its sources.

This project explores evaluation as a repeatable engineering process:

- Test against a fixed set of reference questions.
- Evaluate generated responses against expected outcomes.
- Inspect retrieval and generation failures separately.
- Experiment with retrieval configurations.
- Compare evaluation results across runs.

The goal is to make RAG development measurable, reproducible, and easier to debug.


### Results

<img width="1859" height="333" alt="Screenshot 2026-12-26 141318" src="https://github.com/user-attachments/assets/3c4bfde5-56e5-47c9-aaa4-c3f8cf32e67b" />

<img width="1833" height="731" alt="Screenshot 2026-12-26 141350" src="https://github.com/user-attachments/assets/764a15a8-3f51-4e05-b2ea-709e26980f4c" />

<img width="1849" height="545" alt="Screenshot 2026-12-26 141414" src="https://github.com/user-attachments/assets/f678ebec-8719-40e2-b5cc-78ac3fd56d64" />

<img width="1851" height="438" alt="Screenshot 2026-12-26 141447" src="https://github.com/user-attachments/assets/5f2319b0-fefd-49a9-85c2-ef589a4edcca" />

<img width="665" height="373" alt="Screenshot 2026-12-26 141502" src="https://github.com/user-attachments/assets/fd826a17-d986-4225-a7f4-f42ad2670c3c" />




