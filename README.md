# Complete RAG Notebook

A hands-on, notebook-by-notebook breakdown of how Retrieval-Augmented Generation (RAG) actually works — not just the "load docs, embed, retrieve" happy path you see in most tutorials, but the parts that actually determine whether your RAG system gives good answers or garbage ones.

I built this while learning RAG properly. Instead of stitching together one big pipeline and hoping it works, I broke every stage into its own notebook so I could actually understand what each piece does, compare different approaches, and see where things tend to break.

If you're learning RAG, or you already have a basic pipeline working and want to understand *why* certain techniques matter, this is meant to be a reference you can dip into folder by folder.

---

## What's in here

### 📄 `Dataingestionparsing/`
This is step one — getting text out of real-world documents. Before you can chunk or embed anything, you need clean text, and that's harder than it sounds.

- `dataingestion.ipynb` — general-purpose document loading
- `dataparsingworddoc.ipynb` — extracting text from Word docs
- `dataparsingcsvexcel.ipynb` — parsing CSVs and Excel files, sheet-aware (so it doesn't choke on multi-sheet workbooks)
- `data/` — sample files used across these notebooks

**Why it's here:** most RAG guides assume your input is already plain text. It never is. PDFs have weird formatting, Word docs have embedded tables, Excel files have multiple sheets. This folder deals with that mess up front.

---

### ✂️ `AdvancedChunkingandPreprocessing/`
Once you have clean text, you can't just dump the whole document into a vector database — you need to split it into smaller pieces ("chunks") that can be individually embedded and retrieved.

- `semanticchunking.ipynb` — compares chunking strategies: fixed-size with overlap, sentence-aware splitting, and semantic chunking (using embeddings to detect where the topic actually shifts, instead of just cutting every N tokens)

**Why it's here:** bad chunking is one of the most common — and most overlooked — reasons a RAG system gives bad answers. If you cut a chunk mid-sentence or mid-idea, you lose context, and the model retrieves fragments that don't actually answer the question. This folder is about getting that right.

---

### 🔍 `QueryExhancement/`
This folder isn't about the documents at all — it's about improving the *question* before it's used to search.

- `queryexpansion.ipynb` — generating related search terms so you're not relying on one exact phrasing
- `querydecomposition.ipynb` — breaking a complex, multi-part question into smaller sub-questions
- `HyDE.ipynb` — Hypothetical Document Embeddings: the model writes a fake "ideal answer" to the question first, then searches using *that* instead of the raw question, which often matches better against how the real documents are written

**Why it's here:** users ask messy, vague, or oddly phrased questions. These techniques translate that into something that actually matches the way information is stored in your documents — which has a bigger impact on retrieval quality than most people expect.

---

### 🧠 `VectorEmbeddingsandVectorDatabases/`
The conceptual/reference folder — notes on how text gets turned into vectors, and how vector databases store and search them.

**Why it's here:** it's easy to use embeddings as a black box. This is here for anyone who wants to actually understand what's happening before jumping into the hands-on vector store notebook.

---

### 🗄️ `VectorStore/`
Where the theory becomes practice.

- `chromadb.ipynb` — persisting embeddings to ChromaDB and running retrieval (k-NN search) against them

**Why it's here:** this is retrieval actually working end to end — turning a query into a vector, searching a real vector database, and getting matching chunks back.

---

### 🔀 `HybridRAGSearchTechniques/`
Combines more than one search strategy instead of relying purely on vector similarity.

Covers:
- Dense + sparse hybrid search (vector similarity *and* keyword matching, combined)
- Reranking (reordering retrieved results by relevance before they go to the LLM)
- MMR — Maximal Marginal Relevance (reducing redundant, near-duplicate results in the retrieved set)

**Why it's here:** pure vector search misses exact keyword matches sometimes, and pure keyword search misses meaning-based matches. This is generally the difference between a RAG demo and something that holds up in production.

---

### Root files
- **`main.py`** — a runnable script that ties together a simple end-to-end demo of the pipeline
- **`requirements.txt`** / **`pyproject.toml`** — dependencies (Python 3.11+)
- **`VectorStoreand VectorDatabase.pdf`** — written notes/reference material on vector stores
- **`.gitignore`** — excludes local files like `.env` from version control

---

## Getting started (macOS)

```bash
git clone <repo-url> ~/Desktop/RAG
cd ~/Desktop/RAG

# Recommended: pyenv for Python 3.11
brew install pyenv
pyenv install 3.11.8
pyenv local 3.11.8

python3.11 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

Then either run the demo script:

```bash
python main.py
```

or open the notebooks directly:

```bash
jupyter lab
# or
code .
```

## Environment variables

Create a `.env` file (never commit this) with whatever providers you're using:

```
OPENAI_API_KEY="sk_..."
GROQ_API_KEY="gsk_..."
```

## A rough path through the notebooks

If you want to go in order rather than jumping to what interests you:

1. `Dataingestionparsing/` — load and parse your documents
2. `AdvancedChunkingandPreprocessing/` — split them into chunks
3. `VectorEmbeddingsandVectorDatabases/` — understand embeddings conceptually
4. `VectorStore/` — embed and persist chunks to ChromaDB
5. `QueryExhancement/` — improve how queries are formed
6. `HybridRAGSearchTechniques/` — combine retrieval strategies for better results

## Contributing

Open an issue or PR if you spot something worth improving. When adding notebooks, keep data paths relative and include a short markdown cell explaining how to reproduce your results.

## License

No license file yet — recommend adding MIT or Apache-2.0 if you want others to reuse this freely.

## A note on secrets

If a `.env` file with real API keys was ever committed to this repo's git history, rotate those keys — deleting the file later doesn't remove it from old commits. Worth checking with:

```bash
git log --all --full-history -- .env
```
