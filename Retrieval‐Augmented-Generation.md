As per the project brief, the narrative is inspired by speculative fiction and real-world neuroscience research. The system uses retrieval-augmented generation (RAG): an LLM retrieves relevant chunks from a document corpus and uses them to create new narrative developments.

# 1. Data Sourcing

* Current corpus: **27 papers** from the PubMed Central Open Access Subset, retrieved **17 Aug 2025**
* Search term:
  `"memory"[MeSH Terms] AND "neurotechnology"[All Fields] AND ("ethics"[Subheading] OR "ethics"[All Fields] OR "ethics"[MeSH Terms]) AND "future"[All Fields] AND ("humans"[MeSH Terms]) AND "open access"[filter]`
* Source: [[PubMed Central](https://www.ncbi.nlm.nih.gov/pmc)](https://www.ncbi.nlm.nih.gov/pmc)
* Access: open-access papers, downloaded in XML format → `backend/rag/source_data/pmc_2025_08_17/pmc_result.xml`
* Future plan: expand to more diverse sources, including speculative fiction, to enrich storylines
* Licence info: see `backend/rag/cleaned_data/licences/licenses.md`

# 2. Data Cleaning

* Script: `backend/rag/data_cleaning/clean_xml.py`
* Function: extracts raw article text and licence details, removes XML artefacts
* Output: cleaned text stored in `backend/rag/cleaned_data`

# 3. Vector Database Generation

* Database files: `backend/rag/db/faiss_db`
* Setup script: `backend/rag/setup.py`
* Embedding model: **Phi 3 Mini** (via Ollama)
* Vector DB: **faiss-cpu** for broad compatibility (no GPU required)
* Rationale: Phi 3 Mini offers solid performance within hardware limits

# 4. Chunk Retrieval

* Retrieval served via **API POST requests**
* Request format:

  ```json
  {
    "query_text": "text for the query, phrase/sentence",
    "keywords": ["keywords for the query", ...]
  }
  ```
* Response format:

  ```json
  {
    "items": [
      {
        "text": "chunk content",
        "meta": {
          "title": "article title of the source article"
        }
      }
    ]
  }
  ```

# Notes

* Vector DB creation is **time-intensive**
* Ensure full setup per `backend/README.md` (includes pulling the required LLM)