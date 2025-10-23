<img width="982" height="900" alt="RAG drawio" src="https://github.com/user-attachments/assets/251b046d-1c24-4cb0-a751-0e7f32450d1a" />

As per the project brief, the narrative is inspired by speculative fiction and real-world neuroscience research. The system uses retrieval-augmented generation (RAG): an LLM retrieves relevant chunks from a document corpus and uses them to create new narrative developments. The RAG pipeline is broken up into the following stages:

# 1. Data Sourcing

## PubMed Central documents

The current corpus includes 27 papers from the PubMed Central Open Access Subset, retrieved on 17 August 2025 using a search query combining terms on memory, neurotechnology, ethics, and the future.

This is the search query I used:
```
memory"[MeSH Terms] AND "neurotechnology"[All Fields] AND ("ethics"[Subheading] OR "ethics"[All Fields] OR "ethics"[MeSH Terms]) AND "future"[All Fields] AND ("humans"[MeSH Terms]) AND "open access"[filter]
```

Papers were downloaded in XML format and stored at `backend/rag/source_data/pmc_2025_08_17/pmc_result.xml`. I chose the PubMed Central Open Access Subset to ensure that the articles retrieved would be legally usable within the project. See information about these articles (e.g. authors, licence info) in `backend/rag/cleaned_data/metadata/pmc_metadata.md`.

## Other documents

I tried expanding the search query above for PMC articles but found that some of the resulting articles had little relevance to the project's potential storyline. Because of this, I decided to look for additional documents manually. These documents include news articles, medical articles, and YouTube video transcripts. `.txt` versions of these documents can be found in `backend/rag/cleaned_data` with sources and references in `backend/rag/cleaned_data/metadata/other_metadata.md`.

At the moment, the documents are based mainly on verifiable facts and science, but the brief also mentions "speculative fiction" as a potential document source, which I believe could lead to more diverse and interesting storylines. I am currently looking into including additional speculative fiction sources to broaden the narrative possibilities, but I have struggled to find such resources that aren't limited by copyright.

# 2. Data Cleaning

A Python script located at `backend/rag/data_cleaning/clean_xml.py` processes the XML file/s downloaded from PMC, extracting raw article text and licence information while removing XML formatting artefacts. Cleaned text is stored in `backend/rag/cleaned_data`. Upon adding more XML files from PMC, add the paths to these files to the `XML_PATHS` variable in `backend/rag/data_cleaning/clean_xml.py`.

# 3. Vector Database Generation

The system uses FAISS with CPU support (`faiss-cpu`) to build the vector database, allowing compatibility without GPU hardware. Database files are stored in `backend/rag/db/faiss_db` and generated via the setup script `backend/rag/setup.py`. Embeddings are produced using `nomic-embed-text`, selected for its balance of efficiency and quality on limited hardware.

See `backend/shared/constants.py` and the constant there (`OLLAMA_EMBED_MODEL`) if you want to update the model used to generate embeddings. Note that you will need to pull whichever model you use beforehand.

# 4. Chunk Retrieval

Relevant chunks are retrieved through an API that accepts POST requests only. The following request protocol was agreed on by Iris and I for compatibility with the narrative generation.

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
    "text": chunk text content,
    "metadata": document metadata,
    "id": chunk id
  },
  ...
 ]
}
```

# Adding more documents

To add more documents:

- Add a `.txt` file in `backend/rag/cleaned_data`
- Add metadata about the document in `backend/rag/cleaned_data/metadata/other_metadata.json`. See below. This info should include:
  - The `.txt` filename
  - The document's title
  - document author/s
  - licensing information, if the document was accessed under a licence such as Creative Commons which requires licensing info to be provided
  - A link to the document's source and link text e.g. "DARPA website"
  - Whether this document is fiction
- You should also add fun facts for this new document - see the fun facts wiki page.

## Document metadata

For each document, insert an entry to the top-level object following the below structure. See the existing metadata for examples.
```
"<filename>.txt": {
    "title": "<document title e.g. Restoring Active Memory Program Poised to Launch>",
    "licence": "<document licence info>",
    "authors": [
        "<author name>",
        ...
    ],
    "link_text": "<text to display in a link to the original document e.g. DARPA website>",
    "link": "<link to original document>",
    "is_fiction": true/false, assumed to be false if not given
}
```

# Notes

- Vector database creation is resource- and time-intensive. Be warned!
- Before running the pipeline, ensure that the setup instructions in `README.md` are followed, including installation of the required LLM.
- To skip RAG system setup, set `UPDATE_RAG` in `backend/rag/config.py` to `False`. However, if you do this, then the RAG service may not be available or updated while playing the game which may lead to issues.