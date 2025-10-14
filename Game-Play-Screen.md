## Overview

The **GamePlay** screen drives the main loop of the simulation. It alternates between:

* **Scenario** — shows narrative text and optional image for the current year.
* **Question** — shows a decision prompt with two options (A/B), revealed in stages (question → A → B → all).

It fetches turns from the backend, handles a user’s choice, advances the **year**, and updates the **scenario** accordingly. It also integrates **TTS with BGM ducking**, a **Loading screen with fun facts**, and a **polished staged reveal** for accessibility and pacing.

---

## File Location

```
frontend/src/screens/GamePlay.jsx
```

### Related Files

* API: `frontend/api/single-player/GameApi.{js,jsx}` (`getQuestion`, `submitChoice`, `getFunFacts`)
* Layout: `frontend/src/screens/BasePage.jsx`
* UI:

  * `frontend/src/components/Button/Button.jsx`
  * `frontend/src/components/ExitExperience/ExitExperience.jsx`
  * `frontend/src/components/Loading/LoadingScreen.jsx`
* Audio: `frontend/src/audio/AudioProvider.jsx` (hook: `useBgm`)
* Styles: `frontend/src/styles/GamePlay.css`, global tokens in `frontend/src/styles/tokens.css`

---

## Imports & Dependencies (as used)

* **React**: `useState`, `useEffect`, `useMemo`, `useRef`
* **React Router**: `useNavigate`
* **React Query**: `useQuery` (two queries: current turn; post-choice polling)
* **Audio**: `useBgm` (BGM state + volume ducking during TTS)
* **APIs**:

  * `getQuestion(sessionId)` → current turn (question + options)
  * `submitChoice(sessionId, turnId, year, optionId)` → returns next scenario (text + image)
  * `getFunFacts()` → used while loading the next scenario
* **UI Components**: `Button`, `ExitExperience`, `LoadingScreen`
* **Layout**: `BasePage` wrapper
* **Assets**: `background.jpg` (first scenario fallback image)

---

## State & Variables

* `sessionId` *(number)* — **currently hardcoded** to `37` (replace with `useSession()` when ready).
* `year` *(number)* — starts at `2035`; incremented after a successful submit.
* `screen` *(string)* — `"scenario"`, `"question"`, or `"loading"`.
* `currentTurn` *(object|null)* — result from `getQuestion(sessionId)` (question + options).
* `scenarioData` *(object)* — `{ scenario: string, image: string }` displayed on Scenario.
* `stage` *(number)* — staged reveal in Question view: `0` none → `1` question → `2` A → `3` B → `4` all.
* `option_id` *(number|null)* — user’s selected option (A/B) for submit.
* `isReady` *(bool)* — signals when the next scenario is ready (used by `LoadingScreen`).
* `loadingFacts` *(array)* — fun facts shown while the next scenario is generating.
* **TTS helpers**: `synthRef`, `prevVolRef`, `duckFactor`, plus `speak()` and `cancelTTS()`.

---

## Data Flow & Queries

### 1) Current Turn (Question) Query

* **Key**: `["question", sessionId]`
* **Enabled when**: `screen !== "scenario"` (i.e., we’re going to ask a question)
* **Effect**: Sets `currentTurn` or transitions to `"loading"` if backend isn’t ready yet (and preloads fun facts).

```js
const { data: questionData } = useQuery({
  queryKey: ["question", sessionId],
  queryFn: async () => {
    const result = await getQuestion(sessionId);
    if (!result) {
      setScreen("loading");
      setIsReady(false);
      await fetchFunFacts();
      return null;
    }
    setCurrentTurn(result);
    return result;
  },
  enabled: screen != "scenario",
  refetchIntervalInBackground: true,
});
```

### 2) Post-Choice / Next Scenario Poll

* **Key**: `["scenario", currentTurn, sessionId, year, option_id]`
* **Enabled when**: `screen !== "question"` **and** `currentTurn != null`
* **Effect**: Calls `submitChoice(...)`, waits until the backend returns a **new** scenario (text + image), then:

  * updates `scenarioData`
  * sets `isReady = true`
  * increments `year`
  * caller can switch `screen` back to `"scenario"` (done via `LoadingScreen` → `onContinue`)

```js
const { data: out } = useQuery({
  queryKey: ["scenario", currentTurn, sessionId, year, option_id],
  queryFn: async () => {
    const out = await submitChoice(sessionId, currentTurn.turn_id, year, option_id);
    if (!out.scenario?.text || !out.image?.url) return;                // keep polling
    if (out.scenario.text === scenarioData?.scenario) return;          // unchanged; poll again
    setIsReady(true);
    setScenarioData({ scenario: out.scenario.text, image: out.image.url });
    setYear(year + 1);
  },
  enabled: screen !== "question" && currentTurn != null,
  refetchIntervalInBackground: true
});
```

---

## Event Flow & Handlers

### Continue → Question

* On Scenario: “Continue” button sets `screen = "question"`.
* **Staged reveal** starts (question → A → B → all). If TTS is active and BGM is playing, reveal timings chain to TTS `onend` callbacks; otherwise fallback timers run.

### `handleChoice(option_id)`

* Cancels TTS, sets:

  * `screen = "loading"`
  * `option_id = <selected>`
  * `isReady = false`
* Calls `fetchFunFacts()` for the Loading screen.
* The **post-choice query** (above) polls until a **new** scenario is ready. `LoadingScreen` will call `onContinue` to set `screen = "scenario"`.

```js
const handleChoice = async (option_id) => {
  cancelTTS();
  setScreen("loading");
  setOptionId(option_id);
  setIsReady(false);
  await fetchFunFacts();
};
```

### Exit / Navigation

* `ExitExperience` is rendered in the page; it controls the leave/exit flow for single-player.
* `useNavigate` is available if you want an explicit back/home button (not shown by default in this screen).

---

## UI States

1. **Loading**

* Shows `LoadingScreen` with rotating `funFacts`.
* When `isReady === true`, user can continue (sets `screen = "scenario"`).

2. **Scenario**

* Renders `scenarioData.image` (if present) and `scenarioData.scenario`.
* “Continue” moves to **Question**.

3. **Question**

* Renders `currentTurn.question`, and two `Button`s for options A/B.
* **Staged reveal** classes:

  * Question: `fade-in-out` + `show`/`hide` based on `stage`
  * Options: `choice-btn fade-in-out` + `show`/`hide` via `getButtonStageClass()`

---

## Text-to-Speech (TTS) & Audio Ducking

* Uses the **Web Speech API** and the global **AudioProvider**:

  * If BGM is **playing**, narration **ducks** volume to `volume * 0.3`, restores after TTS ends/errors.
  * Preferred voices are chosen by name (Microsoft/Apple/Google) if available; otherwise fallback to the first voice.
* Auto-read **Scenario** when shown. (Question TTS is present but commented out; staged reveal runs regardless.)
* Muting in the toolbar immediately cancels any ongoing TTS.

---

## CSS Hooks (key classes)

* Scenario container: `.scenario-screen`, `.text-container.menu-glass`
* Scenario image: `.scenario-image > .scenario-img`
* Footer button area: `.scenario-footer`
* Question container: `.question-screen-container`, `.question-container`
* Staged reveal:

  * Text: `fade-in-out show|hide`
  * Buttons: `choice-btn fade-in-out show|hide`
* (Animations/tokens are defined in `styles/GamePlay.css` and `styles/tokens.css`.)

---

## Extending / Customising

* **Swap hardcoded session**: Replace `const sessionId = 37;` with `const { sessionId } = useSession();`
* **Add more options**: Map over `currentTurn.options` to support >2 choices; adapt staged reveal logic accordingly.
* **Change reveal timing**: Tweak fallback timers (`12000/18000/24000 ms`) or TTS chaining.
* **Adjust year start**: Change `useState(2035)` default.
* **Bypass Loading**: If your backend returns scenario synchronously, you can set `screen="scenario"` immediately after submit.

---

## Key Notes / Gotchas

* **Three screens, not two**: The flow now includes a **`"loading"`** state between Question and the next Scenario.
* **Polling logic**: The post-choice query keeps polling until it sees a **new** scenario (text/image differ from current).
* **TTS depends on BGM**: Narration only runs if BGM is playing (toolbar controls this).
* **Fun facts**: Loaded only when entering `"loading"` to keep the wait engaging.
* **Exit flow**: `ExitExperience` handles “quit/leave” UX; there is no explicit “Back” button inside GamePlay.

---

## Minimal Component Skeleton (for reference)

```jsx
<BasePage>
  <ExitExperience roomCode="-1" playerName="single-player" />

  {screen === "loading" && (
    <LoadingScreen
      isReady={isReady}
      funFacts={loadingFacts}
      onContinue={() => setScreen("scenario")}
    />
  )}

  {screen === "scenario" && (
    <div className="scenario-screen">
      <div className="text-container menu-glass">
        {scenarioData.image && (
          <div className="scenario-image">
            <img src={scenarioData.image} alt="scenario" className="scenario-img" />
          </div>
        )}
        <h2 className="fade-in">{scenarioData.scenario}</h2>
      </div>
      <div className="scenario-footer">
        <Button baseButton="btn-primary" title="Continue" action={() => setScreen("question")} />
      </div>
    </div>
  )}

  {screen === "question" && currentTurn && (
    <div className="menu-glass question-screen-container">
      <div className="question-container">
        <h2 className={questionClass}>{currentTurn.question}</h2>
        <div className="choice-container">
          <Button baseButton={optionAClass} title={`${currentTurn.options[0].label}. ${currentTurn.options[0].option_text}`} action={() => handleChoice(currentTurn.options[0].option_id)} />
          <Button baseButton={optionBClass} title={`${currentTurn.options[1].label}. ${currentTurn.options[1].option_text}`} action={() => handleChoice(currentTurn.options[1].option_id)} />
        </div>
      </div>
    </div>
  )}
</BasePage>
```