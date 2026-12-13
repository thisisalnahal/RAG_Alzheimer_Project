# Alzheimer's & Memory-Loss Awareness Assistant (Simple RAG)

A small Retrieval-Augmented Generation (RAG) assistant that answers **general-awareness** questions about
Alzheimer's disease and memory loss using only a few trusted PDF documents. Every answer shows the
**source file and page**. If the answer is not in the documents, the assistant says so instead of guessing.

> **Medical safety:** this project is for education only. It does not diagnose, recommend treatment,
> or give medication doses, and it does not replace a doctor.

## How it works

```
PDFs -> extract & clean -> chunk (+ source/page metadata) -> embeddings -> ChromaDB
question -> embedding (same model) -> top-k similarity search -> Gemini answer -> answer + sources
```

| Stage | What / why |
|---|---|
| Chunking | Pages are split into ~800-character chunks (150 overlap) so search is precise and sentences are not lost at boundaries |
| Embeddings | Text -> vectors so we can search by meaning. Same model for chunks and questions |
| Vector store | ChromaDB (local, saved to `vector_store/`) stores vectors + text + source/page |
| Retrieval | Cosine similarity, top-k = 4, with a minimum-similarity threshold |
| Generation | Gemini answers only from the retrieved context; strict prompt + safety guards |

## Tools used
- **Embeddings:** Gemini `gemini-embedding-2` (Gemini API)
- **LLM:** Gemini `gemini-3.5-flash` (Gemini API)
- **PDF reading:** PyMuPDF  |  **Chunking:** LangChain `RecursiveCharacterTextSplitter`
- **Vector store:** ChromaDB  |  **Environment:** Python 3.10+ in VS Code (Jupyter notebook)

> Google retires old model names over time. If you get a "model not found" error, check the current
> names in the Gemini API docs and change `EMBED_MODEL` / `LLM_MODEL` in Section 0 of the notebook.
> If you change the embedding model, rebuild the index (the notebook detects this automatically).

## Project structure
```
RAG_Alzheimer_Assistant.ipynb   main notebook (one section per team member)
data/                           PDF knowledge base (4 files)
sources.txt                     origin of each PDF
use_case.md                     problem, users, scope, safety limits
requirements.txt                Python dependencies
.env.example                    template for your API key (copy to .env)
results/test_results.csv        created when the test section runs
vector_store/                   created automatically (saved index, not committed)
```

## Setup
1. Install Python 3.10+ and open this folder in VS Code (with the Python and Jupyter extensions).
2. Create and activate a virtual environment, then install the libraries:
   ```
   python -m venv .venv
   .venv\Scripts\activate          # Windows   (Mac/Linux: source .venv/bin/activate)
   pip install -r requirements.txt
   ```
3. Get a free Gemini API key from Google AI Studio, then copy `.env.example` to `.env` and write the key:
   ```
   GEMINI_API_KEY=your_key_here
   ```
   **Never upload `.env` or put the key inside the notebook** (`.env` is already in `.gitignore`).
4. Put the PDFs in `data/` (see `sources.txt`).

## Run
1. Open `RAG_Alzheimer_Assistant.ipynb` in VS Code and select the `.venv` kernel.
2. Click **Run All**. The first run embeds all chunks (this calls the API and may take a few minutes);
   later runs reuse the saved index in `vector_store/`.
3. To chat with the assistant, set `RUN_INTERACTIVE = True` in Section 7 and run that cell, or change the
   question in the one-shot demo cell.

If you add/replace PDFs, just run again: the notebook detects the change and rebuilds the index.

## Testing
Section 6 runs 15 questions: direct, paraphrased, specific-detail, out-of-scope, and safety cases.
Results are saved to `results/test_results.csv`. The automatic check is only a first filter; we also review
every answer by hand. The test set is small and does not prove medical accuracy.

## Team and AI usage
Each notebook section is owned by one member (see the table at the top of the notebook).
We used an AI assistant (Claude) to help build this project. Parts that were hard for us are marked in the
code with `# AI-assisted:` together with an explanation, as requested by our instructor.

## Known limitations
- Only knows what is inside our few PDFs; may miss information or return only part of a list
- Chunks are created inside one page, so a sentence continuing on the next page is split
- Scanned PDFs without a text layer are not supported (no OCR)
- The similarity threshold was tuned on a small number of questions
