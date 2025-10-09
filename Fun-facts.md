Currently in the game, there is a delay between turns as the LLM and image generation services run. We introduced "fun facts" as a way to keep the player entertained during this delay.

# What are fun facts?

For each RAG source document, there are five fun facts currently stored. Here is an example for a research paper about false memories:

> Human memory is not like a perfect computer recording; instead, it's a complex system that reconstructs events and is surprisingly prone to errors and distortions, despite its vital role in learning and daily life.

See backend/rag/fun_facts/fun_facts.json for the full list of these fun facts.

During gameplay, while a player is waiting for their next turn, some of these fun facts will be displayed so the player has something to read through and explore.

# Retrieval of fun facts

## API

Call the API at `rag/fun_facts` with a POST request to retrieve fun facts based on the current game state.

```
Input format: no data given
    
Return format: {
    "data": [
        {
            "fact": "the fact text, probably single sentence",
            "link": "link to the original document",
            "link_text": "text to display for the link e.g. 'Cambridge Core article'"
        },
        ...
        (one item for each fact)
    ]
}
```

The constant `NUM_FUN_FACTS` in backend/rag/fun_facts/retrieve_fun_facts.py will determine the number of fun facts retrieved on each call.

## Logic

Based on whichever documents were retrieved in the last retrieval call to the RAG system, fun facts from those documents will be selected. If that doesn't give enough fun facts, some more will be selected from other sources at random.

Fun facts that have been previously returned the fewest number of times are prioritised to minimise repetition.

# Adding documents and fun facts

After adding a new document, you will need to add fun facts for it. There are two options here:

## Add fun facts manually

You can add the document's fun facts manually in `backend/rag/fun_facts/fun_facts.json`. This document is structured as an object with source document filenames as keys and a list of fun facts (strings) as values. See the file for examples.

For fictional documents, since it is hard to produce factual statements from the text, you can provide an empty list.

## Run a script to generate fun facts

Run `backend/rag/fun_facts/setup.py` from the `backend` folder to create fun facts for new documents automatically using Ollama. This uses the same model as the one currently being used for the rest of the backend (currently `phi3:3.8b`). Ensure you have followed the Ollama setup instructions in `README.md` before running this file.