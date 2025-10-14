
A lightweight **global BGM manager** that:

* Picks tracks based on the **current route** (with wildcard support).
* Supports **multi-track layering** per route (e.g., gallery pads + main theme).
* Exposes a simple **`useBgm()`** hook for UI controls (play/pause/mute/volume).
* Plays nicely with **TTS** (you can duck volume during narration).

**Files**

* `frontend/src/audio/AudioProvider.jsx` — Provider & hook (`useBgm`)
* `frontend/src/App.jsx` — Route → tracks mapping (`routeAudioMap`), Provider wiring

---

## 1) How Audio Is Mapped (per route)

In `App.jsx`, define a `routeAudioMap`. You can assign **one track** or an **array of tracks** to any route.
Wildcards (`/gallery*`) and a fallback (`*`) are supported.

```jsx
// App.jsx (excerpt)
import AudioProvider from "./audio/AudioProvider.jsx";
import mainTheme from "./assets/Heaven_DavidFesliyan.mp3";
import galleryTheme from "./assets/DeepMeditation_DavidFesliyan.mp3";

const routeAudioMap = {
  "/gallery*": [
    { src: mainTheme,   loop: true, volume: 0.1 }, // layer 1
    { src: galleryTheme, loop: true, volume: 0.2 }, // layer 2
  ],
  "*": [{ src: mainTheme, loop: true }],            // fallback for other routes
};
```

**Matching rules**

* Exact match first (e.g., `/story`)
* Then wildcard prefix (e.g., `/gallery*`)
* Finally `*` fallback

> If an array is provided, the provider creates multiple `<audio>` players and mixes them. Gains are auto-normalized if not provided.

---

## 2) Provider Setup

Wrap your routes with the provider (already done in `App.jsx`):

```jsx
<AudioProvider
  routeAudioMap={routeAudioMap}
  initialVolume={0.38}       // master gain (0–1)
  // crossfadeMs={1000}      // reserved prop; not used yet
>
  {/* ...App content... */}
</AudioProvider>
```

**Props**

* `routeAudioMap`: object with route → track(s)
* `initialVolume`: master volume on first load (0–1)
* `crossfadeMs`: reserved for future crossfade support

---

## 3) Using the Hook in Screens / UI

```jsx
import { useBgm } from "../audio/AudioProvider";

const { play, pause, mute, unmute, setVolume, volume, isMuted, isPlaying, currentSrc } = useBgm();
```

**Controls & State**

* `play()` / `pause()` — start/stop all current route tracks
* `mute()` / `unmute()` — toggle silence (keeps state)
* `setVolume(v)` — set master loudness (0–1)
* `volume` — current master volume
* `isMuted` — boolean
* `isPlaying` — any active track currently playing
* `currentSrc` — the first (primary) track’s `src` for the active route

> On `play()`, the provider emits a small window event: `bgm-play`
> (useful if you want screens to re-queue narration on resume).

---

## 4) Multi-Track Layering

You can layer multiple tracks on a route by passing an **array**.
Each entry supports:

```ts
{ src: string, loop?: boolean, gain?: number, volume?: number }
```

* `gain`/`volume` per track are optional; if absent, the provider auto-balances layers.
* All tracks on the current route share the master `volume` and `isMuted`.

**Example**

```js
"/gallery*": [
  { src: pad1, loop: true, gain: 0.6 },
  { src: motif, loop: true, gain: 0.4 },
]
```

---

## 5) TTS Integration (ducking)

When using the Web Speech API for narration, you can **duck** BGM:

```js
// in your component (e.g., GamePlay)
const { setVolume, volume, isMuted, isPlaying } = useBgm();

const prevVolRef = useRef(null);
const DUCK = 0.3;

function beforeSpeak() {
  if (!isPlaying || isMuted) return;
  prevVolRef.current = volume;
  setVolume(Math.max(0, Math.min(1, volume * DUCK)));
}

function afterSpeak() {
  if (prevVolRef.current != null) setVolume(prevVolRef.current);
  prevVolRef.current = null;
}
```

This is the pattern used in `GamePlay.jsx`: lower BGM → speak → restore BGM.

**Why this approach (programmatic players)**

* Managing multiple concurrent tracks and instant volume updates for **ducking during TTS** is simpler with **imperative `Audio()` objects** than juggling multiple JSX `<audio>` elements across screens.
* Avoids inadvertent React re-mounts of `<audio>` during route changes that can interrupt playback.
* Gives consistent control despite browser autoplay nuances.

---

## 6) Common Modifications

* **Change track for a page** → edit `routeAudioMap` in `App.jsx`
* **Add music to a new page** → add key for that route
* **Use wildcard for sub-routes** → `/foo*`
* **Default volume** → tweak `initialVolume`
* **Force mute/unmute** → call `mute()` / `unmute()` from any UI
* **Show playing state** → read `isPlaying` (for toggling icons)

---

## 7) Troubleshooting

* **No sound on first load**: some browsers require a **user gesture** before playback. Wire a “Play” button that calls `play()` once.
* **Volume not changing**: ensure you’re not overriding per-track `gain` too high; master `setVolume()` multiplies per-track gain.
* **Route changed but music didn’t**: confirm the path matches your exact or wildcard rule, otherwise it’ll fall back to `*`.

---

## 8) Future Extensions (supported by design)

* Crossfade between route changes (`crossfadeMs`)
* Persist `volume` / `isMuted` to `localStorage`
* Add a separate **SFX bus** (second provider or channel) if you need sound effects independent of BGM

---

## 9) Audio Sources / Credits

We currently use royalty-free music from Fesliyan Studios:

* **Heaven** — [https://www.fesliyanstudios.com/royalty-free-music/download/heaven/2406](https://www.fesliyanstudios.com/royalty-free-music/download/heaven/2406)
* **Deep Meditation** — [https://www.fesliyanstudios.com/royalty-free-music/download/deep-meditation/310](https://www.fesliyanstudios.com/royalty-free-music/download/deep-meditation/310)

(Imported as `Heaven_DavidFesliyan.mp3` and `DeepMeditation_DavidFesliyan.mp3` in `/src/assets`.)
