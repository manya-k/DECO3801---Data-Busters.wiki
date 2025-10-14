The story state is a **compressed historical record system** that tracks key events, decisions, and thematic developments throughout the game’s progression. It enables the LLM to:
* Remember what has happened previously
* Generate coherent content based on past choices
* Avoid repetitive or contradictory plotlines
* Create a truly evolving and continuous storytelling experience

## 1. Core Components:
```
{
    "history": [
        "Turn 1: Government announces memory editing policies, public debates begin",
        "Turn 2: International standards created, underground networks emerge",
        "Turn 3: ..."
    ]
}
```

## 2. Key Functions:
* **create_story_state()**: Creates the initial story state for the first round (year 2035).
* **update_story_state()**: Updates the story state each round, maintaining a history of the most recent 50 rounds.
* **Automatic Compression**: When exceeding 50 rounds, the oldest records are automatically removed to maintain performance.

## 3. Database Integration:
* Storage Location: Turn.story_state (JSONField)
* Update Timing: Each time a new question or scenario is generated
* Usage Scenarios:
* * Provides historical context during question generation
* * Ensures narrative continuity during scenario generation
* * Maintains thematic consistency across rounds

Implementation Example
```
# first round
story_state = create_story_state(
    scenario_summary="Government announces new memory editing technology capabilities"
)

# subsequent updates
updated_state = update_story_state(
    current_state=previous_turn.story_state,
    new_scenario_summary=user_choice.scenario_summary
)
```

## 4. Benefits:
* Narrative Coherence: Each new question takes into account the story’s past developments.
* Repetition Avoidance: Prevents the recurrence of identical themes or solutions.
* Progressive Complexity: Introduces increasingly complex challenges as the story advances.
* Personalized Experience: Customizes content based on the player’s previous choices.