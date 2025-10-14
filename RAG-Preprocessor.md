**RAG Preprocessor** converts complex academic research materials into clear, accessible language, enhancing both the quality and speed of content generation.

# What is RAG Preprocessing?
The RAG preprocessor is a specialized content processing module that optimizes retrieved academic materials before they enter the main LLM generation pipeline:
* Compression: Summarizes lengthy content into concise texts of fewer than 50 words.
* Simplification: Translates academic language into easy-to-understand expressions.
* Fidelity: Preserves key facts and research findings.
* Optimization: Improves LLM processing efficiency and generation quality.

## 1. Core Functions
```
def preprocess_rag_chunks(rag_chunks: list) -> str:
    """
    Preprocess RAG retrieval results by compressing and simplifying the content.
    """
    # 1. Merge retrieved chunks
    # 2. Call the preprocessing model
    # 3. Return a simplified summary within 50 words
```

## 2. Preprocessing Prompt Features:
* Strict 50-word limit
* Language must be understandable to a 12-year-old
* Maintains scientific accuracy
* Focuses on policy-relevant information

## 3. Technical Implementation
* Model Used: gemma3:1b-it-qat (lightweight model)
* Processing Time: Typically 5–15 seconds
* Input Format: Raw academic text retrieved by RAG
* Output Format: Simplified summary within 50 words

## 4. Integration Points
* In generate_and_save_question(): Processes contextual information for question generation
* In generate_and_save_scenario(): Processes research background for scenario generation
* Automatic Trigger: Invoked automatically after each RAG retrieval

## 5. Example Workflow
Input (Academic content):   
`"The neuroplasticity-based memory consolidation process involves complex synaptic modifications through long-term potentiation mechanisms, affecting declarative memory formation and retrieval efficiency in clinical populations..."`   
Output   
`"Brain changes help form memories through connection strengthening. This affects how people remember things and can be used to help patients with memory problems recover."`   

## 6. Benefits
* Improved Comprehension: The LLM can process simplified content more effectively.
* Faster Generation: Reduces input complexity to speed up generation.
* Enhanced Content Quality: Provides a more understandable research background.
* Lower Computational Cost: Reduces the processing load on the main model.


