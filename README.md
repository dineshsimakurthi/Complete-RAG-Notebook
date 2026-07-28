# RAG — Retrieval-Augmented Generation Experiments

## Project Title
RAG — Retrieval-Augmented Generation Experiments

## Description
A research and prototype toolkit for experimenting with Retrieval-Augmented Generation (RAG) patterns in Python. The repository contains notebooks, scripts, sample data, and exports for workflows that include document ingestion/parsing, semantic chunking and preprocessing, query enhancement techniques (expansion, decomposition, HyDE), vector embeddings, and vector-store experiments using ChromaDB. Intended for researchers and engineers exploring retrieval + LLM pipelines.

## Table of Contents
- [Features](#features)  
- [Installation](#installation)  
- [Usage](#usage)  
- [Project Structure](#project-structure)  
- [Dependencies](#dependencies)  
- [Configuration](#configuration)  
- [How the Notebooks Work](#how-the-notebooks-work)  
- [Running a Simple RAG Pipeline](#running-a-simple-rag-pipeline)  
- [Data & Storage](#data--storage)  
- [Contributing](#contributing)  
- [License](#license)  
- [Contact / Author](#contact--author)

## Features
- Document ingestion demos for TXT, DOCX, PDF, CSV and Excel with sheet-aware parsing.
- Semantic chunking and preprocessing experiments (tokenization, overlap, sentence-aware chunking).
- Query enhancement: expansion, decomposition, HyDE (Hypothetical Document Embeddings).
- Vector embedding + vector store experiments using Chroma.
- Notebook-first workflow for rapid interactive exploration and reproducible experiments.
- Example exports of Chroma DB files for reproducibility.

## Installation (macOS)
1. Clone the repository:
   ```bash
   git clone <repo-url> ~/Desktop/RAG
   cd ~/Desktop/RAG
   ```
2. Install Python 3.11+ (the project uses 3.11 in pyproject). Using pyenv (recommended):
   ```bash
   brew install pyenv
   pyenv install 3.11.8
   pyenv local 3.11.8
   ```
3. Create and activate a virtual environment:
   ```bash
   python3.11 -m venv .venv
   source .venv/bin/activate
   ```
4. Install dependencies:
   - With pip:
     ```bash
     pip install -r requirements.txt
     ```
   - With poetry (if pyproject.toml used):
     ```bash
     brew install poetry
     poetry install
     ```
5. (Optional) Install VS Code Python extension and Jupyter extension for notebook editing.

## Usage
- Run the main demo script (if present):
  ```bash
  python main.py
  ```
  This typically runs an end-to-end demo or orchestrates notebook utilities.

- Open and run notebooks via Jupyter or VS Code:
  ```bash
  jupyter lab
  # or
  code .
  # then open .ipynb files in VS Code
  ```

- Key notebooks (open to run step-by-step):
  - Data ingestion & parsing:
    - Dataingestionparsing/dataingestion.ipynb
    - Dataingestionparsing/dataparsingworddoc.ipynb
    - Dataingestionparsing/dataparsingcsvexcel.ipynb
  - Chunking & preprocessing:
    - AdvancedChunkingandPreprocessing/semanticchunking.ipynb
  - Query enhancement:
    - QueryExhancement/queryexpansion.ipynb
    - QueryExhancement/querydecomposition.ipynb
    - QueryExhancement/HyDE.ipynb
  - Vector store experiments:
    - VectorStore/chromadb.ipynb

Examples:
- Ingest a Word doc, chunk into 500-token segments with 50-token overlap, embed chunks via your embedding model, persist to Chroma, and run k-NN retrieval.
- Run HyDE notebook to generate hypothetical documents for low-shot retrieval improvement, then re-embed and test retrieval.

## Project Structure (overview)
- .env — environment variables (API keys). Do not commit secrets.
- main.py — high-level script or demo runner (if present).
- requirements.txt / pyproject.toml — dependency manifests.
- Dataingestionparsing/ — notebooks and sample files for ingestion and parsing.
  - data/ — sample input documents (word_files, csvs, etc.)
- AdvancedChunkingandPreprocessing/ — chunking strategy experiments and notes.
- QueryExhancement/ — notebooks for query expansion, decomposition, HyDE + exported vector DBs (output/).
- VectorStore/ — experiments with ChromaDB (chromadb.ipynb).
- HybridRAGSearchTechniques/ — reranking, MMR, hybrid dense+sparse experiments.
- VectorEmbeddingsandVectorDatabases/ — notes and placeholders for embeddings & DBs.

When inspecting files, look for README-like text in notebook markdown cells and helper .py scripts if present.

## Dependencies
Refer to requirements.txt and pyproject.toml for exact pinned versions. Commonly used packages in this repo:
- Python 3.11+
- langchain (or langchain-core)
- chromadb
- sentence-transformers or OpenAI embeddings
- pandas, openpyxl (Excel)
- unstructured, python-docx, docx2txt (Word/PDF parsing)
- python-dotenv (env loading)
- jupyterlab / ipykernel

Install using:
```bash
pip install -r requirements.txt
```

## Configuration
- Environment variables are loaded from .env (example present). Do NOT commit actual secrets.
- Typical environment variables to set:
  - OPENAI_API_KEY — OpenAI API key (if using OpenAI embeddings/LLM)
  - GROQ_API_KEY — (present in .env locally) used for Groq provider integrations
  - CHROMA_SETTINGS — path/config for Chroma DB (if used)
- Example .env (DO NOT paste real keys):
  ```
  OPENAI_API_KEY="sk_..."
  GROQ_API_KEY="gsk_..."
  ```
- Notebook cells typically read .env using python-dotenv or os.environ. Check the top of each notebook for provider-specific setup.

## How the Notebooks Work (concise walkthrough)
1. Data ingestion notebooks load source files from Dataingestionparsing/data/.
2. Preprocessing cells clean text, detect language, normalize whitespace, and optionally remove boilerplate.
3. Chunking notebooks show different strategies:
   - Fixed-token chunking (tokenizers + overlap)
   - Sentence-aware chunking (preserve sentence boundaries)
   - Semantic chunking (use embeddings / clustering to form semantic chunks)
4. Embedding cells call a chosen embedding model (OpenAI, sentence-transformers, etc.) to produce vectors.
5. Vector store notebooks persist vectors to Chroma and demonstrate retrieval patterns (k-NN, MMR, reranking).
6. Query enhancement notebooks generate query variants (expansion, decomposition) or HyDE samples to improve retrieval robustness.
7. Evaluation cells compare retrieval/answer quality (precision@k, qualitative examples).

## Running a Simple RAG Pipeline (example commands)
1. Activate venv and set keys:
   ```bash
   source .venv/bin/activate
   export OPENAI_API_KEY="..."   # or set in .env
   ```
2. Run a prebuilt script/notebook:
   ```bash
   python main.py                # if available
   # OR run interactively:
   jupyter lab
   ```
3. Steps inside notebook:
   - Load documents -> preprocess -> chunk -> embed -> persist to Chroma -> run retrieval -> call LLM to synthesize final answer.

## Data & Storage
- Data directory: Dataingestionparsing/data/
- Example Chroma DB exports: QueryExhancement/output/.../chroma.sqlite3
- Chroma persistence uses local SQLite files by default in these experiments — back them up if you need reproducibility.

## Tests
- No automated test suite detected. For notebooks, prefer reproducible runs via papermill or converting critical flows into small scripts and adding pytest tests.

## Contributing
- File issues for bugs/feature requests.
- Fork, create a branch, add changes, and open a PR.
- When contributing notebooks:
  - Keep data paths relative.
  - Include a short markdown cell describing reproducibility steps.
  - Avoid committing secrets (.env should be in .gitignore).
  - Add small scripts or unit tests for non-notebook logic where feasible.

## License
No LICENSE file included. Recommend adding a license (MIT, Apache-2.0, or similar) to clarify reuse terms.

## Contact / Author
For questions or collaboration, open an issue in this repository or contact the maintainer listed in project metadata.

---

Notes & Security
- The repository contains an .env file locally; ensure you rotate any exposed keys and add .env to .gitignore to avoid accidental commits.
- Notebook outputs and DB exports can be large; consider cleaning outputs before committing.
