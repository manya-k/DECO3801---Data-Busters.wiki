As per the project brief, the narrative is inspired by speculative fiction and real-world neuroscience research. The system uses retrieval-augmented generation (RAG): an LLM retrieves relevant chunks from a document corpus and uses them to create new narrative developments.



# 1. Data Sourcing

The current corpus consists of 27 papers from the PubMed Central Open Access Subset, retrieved on 17 August 2025 using a targeted search string combining terms on memory, neurotechnology, ethics, and the future.

I used the following search query:
```
memory"[MeSH Terms] AND "neurotechnology"[All Fields] AND ("ethics"[Subheading] OR "ethics"[All Fields] OR "ethics"[MeSH Terms]) AND "future"[All Fields] AND ("humans"[MeSH Terms]) AND "open access"[filter]
```

Papers were downloaded in XML format and stored at `backend/rag/source_data/pmc_2025_08_17/pmc_result.xml`. PubMed was chosen for its open-access licensing, ensuring content is usable within the project. Licence information for all documents is recorded in `backend/rag/cleaned_data/licences/licenses.md`.

In the future, the corpus will expand to include additional scientific and speculative fiction sources to broaden the narrative possibilities.

# 2. Data Cleaning

A Python script located at `backend/rag/data_cleaning/clean_xml.py` processes the downloaded XML file/s, extracting raw article text and licence information while removing XML formatting artefacts. Cleaned text is stored in `backend/rag/cleaned_data`.

# 3. Vector Database Generation

The system uses FAISS with CPU support (`faiss-cpu`) to build the vector database, allowing compatibility without GPU hardware. Database files are stored in `backend/rag/db/faiss_db` and generated via the setup script `backend/rag/setup.py`. Embeddings are produced using Phi 3 Mini through Ollama, selected for its balance of efficiency and quality on limited hardware.



# 4. Chunk Retrieval

Relevant chunks are retrieved through an API that accepts POST requests. The following request protocol was specified by Iris for compatibility with the narrative generation.

Request structure:
```
{
 "query_text": "text for the query, phrase/sentence",
 "keywords": ["keywords for the query", ...]
}
```

Return structure:
```
{
 "items": [
  {
   "text": "chunk content",
   "meta": {
    "title": "article title of the source article"
   }
  }, ...
 ]
}
```

# Notes

- Vector database creation is resource- and time-intensive and will happen automatically when you first run the backend. Be warned!
- Before running the pipeline, ensure that the setup instructions in `backend/README.md` are followed, including installation of the required LLM.
