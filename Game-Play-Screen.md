## Overview

The **GamePlay screen** is the central interactive view where players experience the simulation/game. It alternates between two modes:

* **Scenario Screen** – presents the player with a contextual scenario for the current year.
* **Question Screen** – presents a decision-making question with multiple choice options.

The screen manages progression through the simulation by fetching data from the backend, handling user decisions, and moving forward in time.

## File Location

```
frontend/src/screens/GamePlay.jsx
```

## Imports & Dependencies

* **React Hooks**

  * `useState`, `useMemo` – for local state and memoisation.
* **React Query**

  * `useQuery` – for fetching scenarios/questions from the API.
* **React Router**

  * `useNavigate` – for navigation (e.g., returning to home screen).

* **APIs**
  * `getScenario(year)` – retrieves scenario text for a given year.
  * `getQuestion(year)` – retrieves question and choices for a given year.
  * `submitChoice(year, answer, clientId, 1)` – submits the chosen option to the backend.

* **Components**

  * `Button` – custom button component.

* **Styling**

  * `GamePlay.css` – screen-specific styles.


## State & Variables

* `year` *(number)* – simulation year, starts at `2035` and increments after each decision.
* `screen` *(string)* – determines the current UI state:

  * `"scenario"` – scenario text view.
  * `"question"` – question with choices view.

## Data Fetching

### Scenario Query

* Triggered only when `screen === "scenario"`.
* Key: `["scenario", year]`.
* Fetches the year-specific scenario.

### Question Query

* Triggered only when `screen === "question"`.
* Key: `["question", year]`.
* Fetches the year-specific question and multiple-choice options.


## Event Handlers

### `handleChoice(answer)`

* Submits the selected choice via `submitChoice`.
* Parameters:

  * `year` – current year.
  * `answer` – player’s choice key.
  * `clientId` – stable identifier.
  * `1` – placeholder (likely for weighting/difficulty).
* After submission:

  * Resets screen to `"scenario"`.
  * Increments `year` by 1 (progression).


## UI Flow

1. **Loading/Error States**

   * Displays `"Loading..."` or error message depending on fetch state.

2. **Scenario Screen**

   * Shows scenario text (`scenarioData.scenario`).
   * "Continue" button advances to `"question"` screen.

3. **Question Screen**

   * Shows the year’s question (`questionData.question`).
   * Displays choices dynamically (`questionData.options`).
   * Clicking a choice triggers `handleChoice`.

4. **Navigation**

   * A **Back button** returns to the home screen (`navigate("/")`).


## Component Structure

```plaintext
<div class="screen">
 ├─ Button (Back)
 ├─ Scenario Screen (if screen="scenario")
 │   ├─ Scenario text
 │   └─ Continue button
 └─ Question Screen (if screen="question")
     ├─ Question text
     └─ Choices (mapped to buttons)
```

## Key Notes

* **State-driven UI** – scenario/question screens are mutually exclusive.
* **Client Persistence** – `clientId` ensures session continuity across refreshes.
* **Simple Progression** – each answered question moves the player to the next year.
* **Backend Integration** – minimal UI complexity, all decision tracking handled server-side.
