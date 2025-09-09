The system relies on carefully structured prompts to guide the LLM in generating branching narrative questions and contextual descriptions. Prompt design ensures the output is consistent, structured, and usable for both narrative flow and image generation.

# 1. Objectives of Prompt Design
1. Prompts in this project serve three main goals:
2. Generate multi-choice(4) questions that drive the story forward.
3. Produce structured narrative descriptions that integrate player choice, retrieved context, and timeline progression.
4. Output image-text descriptions that include characters, actions, and environment elements for visual rendering for each options.

# 2. Prompt Template Structure
Each prompt is composed of the following components:
* Year: The in-game year (e.g., 2037).
* Previous Round Summary: A short recap of what has already happened.
* Retrieved Context: Chunks from RAG providing factual/scientific/ethical background.
* Player Choice (if applicable): What the player selected in the previous round.
* Task Instruction: Explicitly stating whether the model should generate a question or a narrative description.
* Output Format Requirement: JSON-like format to ensure consistent parsing.

# 3. Workflow Integration
* generate_question() → Calls the build_question_prompt Template, inserts context, parses output.
* generate_description() → Calls the build_description_prompt Template, integrates player choice, parses output.
* generate_image_text() → Calls the build_image_text_prompt Template, retrieve options, parses output.

# 4. Validation function
* validate_question_options() → Validate that question result has exactly four valid options.
* validate_description_scenario() → Validate that description result has exactly 5 scenario sentences.
* refine_question_options() → Attempt to fix invalid options by regenerating only the options array.
* validate_image_texts() → Validate that exactly 4 unique image texts are generated.

# 5.Test files
* test_question_prompt.py → Test the output of generate_question()
* test_description_prompt.py → Test the output of generate_description()
* test_image_prompt.py → Test the output of generate_image_text()
* test_generate.py → Test those three function together
* test_rag_integration.py → Test adding the RAG into the LLM to generate question and description.

# 6.Future Expansion
* Combine the generate.py with Model through the Core Business logic file share/services.py (To generate and save the data)
* Create View foe the LLM API
