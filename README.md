# Self-RAG Business Assistant

A notebook-based experiment in self-reflective retrieval-augmented generation (Self-RAG). The notebooks progressively develop a LangGraph workflow that answers general questions directly and uses company documents for company-specific questions. The final version is `self_rag_7.ipynb`.

## Features

- Chooses whether a question needs company-document retrieval.
- Searches a local FAISS index using Jina embeddings and filters retrieved passages for relevance.
- Generates answers from retrieved context, checks whether claims are supported, and revises unsupported answers.
- Rewrites the retrieval query when an answer is judged not useful, with bounded retry loops.

## Project structure

```text
.
├── self_rag_1.ipynb
├── self_rag_2.ipynb
├── self_rag_3.ipynb
├── self_rag_4.ipynb
├── self_rag_5.ipynb
├── self_rag_6.ipynb
├── self_rag_7.ipynb       # Latest workflow version
├── Documents/             # Company policies, profile, and product/pricing PDFs
└── faiss_db/              # Existing FAISS index and metadata
```

`self_rag_1.ipynb` starts with a retrieval decision and retrieval setup. Later notebooks add passage relevance checks, context-grounded generation, support verification and revisions, and finally usefulness checks and retrieval-query rewriting. The final workflow loads the existing FAISS index from faiss_db/ rather than rebuilding it. The Documents/ directory contains the source PDFs associated with the index.

## Setup

Use Python 3.10 or newer. From the project directory:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
```

Create a `.env` file in the project directory with the provider credentials:

```dotenv
JINA_API_KEY=your_jina_api_key
GOOGLE_API_KEY=your_google_ai_api_key
```

`JINA_API_KEY` is used by `JinaEmbeddings`; `GOOGLE_API_KEY` is used by the Google GenAI chat model. Keep `.env` private.

## Run

Start Jupyter from the project directory so the relative paths to `Documents/` and `faiss_db/` resolve:

```bash
jupyter notebook
```

Open `self_rag_7.ipynb` and run its cells from top to bottom. It loads the existing local index, initializes the Gemini model (`gemini-3.5-flash-lite`), compiles the graph, and runs the sample question in the final cell. The earlier numbered notebooks show intermediate workflow versions. The code makes calls to the Jina and Google GenAI services, so valid API credentials and network access are required.
