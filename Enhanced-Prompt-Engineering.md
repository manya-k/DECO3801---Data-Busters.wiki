# Comprehensive Prompt Template Reconstruction
The prompt templates have been fully restructured using child-friendly language and stage-based thematic guidance, significantly improving the quality and consistency of generated content.

What Changed?
The prompt engineering optimization focuses on addressing previous issues of complexity and inconsistency in generated outputs:
* Simplified Language: Replaced complex academic expressions with language understandable to a 10-year-old.
* Stage-Based Guidance: Divides thematic development into distinct stages by year.
* Story Coherence: Integrates story state management for narrative continuity.
* Output Validation: Enhances content filtering and quality checking.

## 1. Phase-Based Theme Progression
```
**2035–2039: Testing and Safety Phase**

“Early tests, safety regulations, doctor training, first clinics, basic privacy laws.”

**2040–2049: Public Access Phase**

“Public hospitals offer the service, cost issues arise, insurance disputes, inequality between rich and poor.”

**2050–2059: Work and Education Phase**

“Job transformations, school programs, memory aids for learning, workplace regulations.”

**2060–2069: Government Control Phase**

“Government surveillance, use of memory evidence in courts, citizen record management, voting concerns.”

**2070–2079: Global Conflict Phase**

“International disputes over memory technology, trade wars, memory espionage, cultural preservation efforts.”

**2080+: New Society Phase**

“Children grow up with memory technology, transformed human nature, memory trading, questions of identity.”
```

## 2. Simplified Language Requirements
Old prompt  
`"Generate sophisticated policy-oriented questions considering multi-stakeholder perspectives, regulatory frameworks, and socioeconomic implications..."`.  
New prompt  
`"Make a question about what people should do next. `
`Use words a 10-year-old can understand. `
`Ask about real choices people need to make."`

## 3. Story Context Integration
Historical context handling:
```
if "Story History:" in context_block:
    world_ctx = f"""
    Story History (HIGH PRIORITY):
    {context_block}
    
    Initial Setting (reference only): {background}
    """
```

## 4. Content Validation Enhancements
Keyword filter:
```
def validate_question_options(result: dict) -> bool:
    if "keywords" in opt.lower():
        print(f"Validation failed: Option contains 'keywords': {opt}")
        return False
```

## 5. Output Quality Controls
**Question Generation Requirements:**
* Short sentences of 18–35 words
* Avoid single long sentences
* Build upon historical developments
* Provide two mutually exclusive choices

**Scenario Generation Requirements:**
* 6–9 short sentences, totaling 80–150 words
* Must mention the current year
* Based on the story’s historical progression
* Include specific outcomes and reactions

## 6. Template Structure
Core Template Components:
* World State Setup: Year, phase, and theme
* Story History: Highest-priority contextual reference
* Generation Requirements: Simplified task instructions
* Output Format: Standardized JSON structure
* Quality Check: Content validation rules

## 7. Benefits
* Improved Comprehensibility: Content is easier to understand and engage with
* Enhanced Consistency: Stage-based themes ensure logical progression
* Reduced Errors: Stricter validation and filtering mechanisms
* Increased Engagement: Simplified language enhances user experience
* Narrative Coherence: Integrated historical context prevents contradictions
