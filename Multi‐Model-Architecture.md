Multi-Model Architecture assigns specialized, optimized models to different types of content generation tasks, improving both output quality and system efficiency.

What is Multi-Model Architecture?
The multi-model architecture is a task-specific AI model allocation system that selects the most suitable model based on the characteristics of each content type:
* Task Specialization: Each content type uses a dedicated, optimized model.
* Automatic Fallback: If a model is not installed, the system automatically switches to the default model.
* Performance Optimization: Balances output quality and computational resource usage.
* Flexible Configuration: Easily supports adding or replacing models.

## 1. Model Assignment Strategy
Task Type | Dedicated Model | Fallback Model | Features
-- | -- | -- | --
Question Generation | phi3:3.8b | phi3:3.8b | Strong logical reasoning, fluent language
Scenario Description | qwen3:4b | phi3:3.8b | Excellent creative writing, strong narrative ability
Image Description | gemma3:1b-it-qat | phi3:3.8b | Lightweight and fast, accurate visual description
RAG Preprocessing | gemma3:1b-it-qat | phi3:3.8b | Efficient summarization, strong language simplification ability
Text Embedding | nomic-embed-text | No fallback | Specialized embedding model, essential

## 2. Configuration `constants.py`
```
OLLAMA_LLM_MODEL_QUESTION = "phi3:3.8b"        # Question generation  
OLLAMA_LLM_MODEL_SCENARIO = "qwen3:4b"         # Scenario generation  
OLLAMA_LLM_MODEL_IMAGE    = "gemma3:1b-it-qat" # Image description  
OLLAMA_PREPROCESS_MODEL   = "gemma3:1b-it-qat" # RAG preprocessing  
OLLAMA_EMBED_MODEL        = "nomic-embed-text" # Text embedding  

```

## 3. Automatic Fallback Mechanism
```
def call_ollama(prompt: str, model: str = None) -> dict:
    """
    Automatic fallback mechanism to ensure system stability.
    """
    selected_model = model if model else OLLAMA_LLM_MODEL_QUESTION
    # If the specified model is unavailable, automatically use phi3:3.8b
```

## 4. Implementation in Generation Functions
question generation:
```
result = call_ollama(prompt, QUESTION_SCHEMA, model=OLLAMA_LLM_MODEL_QUESTION)
```
scenario generation:
```
result = call_ollama(prompt, DESCRIPTION_SCHEMA, model=OLLAMA_LLM_MODEL_SCENARIO)
```
image_text generation:
```
result = call_ollama(prompt, single_image_schema, model=OLLAMA_LLM_MODEL_IMAGE)
```

## 5. Installation Requirements
Required Models:
* phi3:3.8b: Default fallback model — must be installed
* nomic-embed-text: RAG embedding model — must be installed

Optional Models (for performance optimization):
* qwen3:4b: Specialized for scenario generation, requires more resources
* gemma3:1b-it-qat: Lightweight model suitable for image description and preprocessing

## 6. Benefits
* Quality Optimization: Each task uses the most suitable model
* Resource Efficiency: Lightweight models handle simpler tasks
* System Stability: Automatic fallback ensures continuous availability
* Easy Maintenance: Modular configuration simplifies management