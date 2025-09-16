# Audio System (AudioProvider)

This project uses a **global audio provider** to manage background music (BGM).
It automatically selects tracks based on the current route and provides simple functions to control playback.

* **`/audio/AudioProvider.jsx`** → Core audio logic (provider + controls).
* **`App.jsx`** → Defines which routes get which tracks (`routeAudioMap`).

---

## How Audio Is Mapped

Audio is assigned per page (route) in `App.jsx`:

```js
const routeAudioMap = {
  "*": { src: mainTheme, loop: true },   // fallback for all pages
  "/story": { src: storyTheme, loop: true },
  "/how-to-play": { src: howToTheme, loop: false },
};
```

* `*` → fallback music if no specific match.
* `src` → file path or imported audio file.
* `loop` → whether the track repeats.

**To add music for a new page:**
Add another entry with the page’s route path as the key.

---

## Provider Setup

Wrap the app in the provider:

```jsx
<AudioProvider routeAudioMap={routeAudioMap} initialVolume={0.35}>
  {children}
</AudioProvider>
```

* `routeAudioMap`: defines page → track mapping.
* `initialVolume`: default loudness (0 to 1).

 **To change the startup volume:**
Change the `initialVolume` value.

---

## Exposed Controls

Any component can access audio controls with the hook:

```js
import { useBgm } from "../audio/AudioProvider";
const { play, pause, mute, unmute, setVolume, volume, isMuted, currentSrc } = useBgm();
```

Available functions/state:

* `play()` / `pause()` → start or stop music.
* `mute()` / `unmute()` → toggle silence.
* `setVolume(v)` → set loudness (0 = silent, 1 = max).
* `volume` → current volume level.
* `isMuted` → mute state (true/false).
* `currentSrc` → currently playing file.

**To build a custom audio UI:**
Call these functions inside buttons or sliders.

---

## Modifying Behavior

* **Change which track plays** → edit `routeAudioMap`.
* **Change looping** → set `loop: false` for a track.
* **Change default volume** → update `initialVolume` in `App.jsx`.
* **Force mute/unmute globally** → use `mute()` / `unmute()` inside a component.

---

## Future Extensions

The provider is written so it can be extended:

* Add **crossfade** between tracks (placeholder `crossfadeMs` already exists).
* Save **user preferences** (volume/mute) in `localStorage`.
* Support **sound effects (SFX)** by adding a second `<audio>` channel. (Text to Speech)

---

## Source

The audio used are royalty free and were sourced from [here](https://www.fesliyanstudios.com/royalty-free-music/download/heaven/2406)