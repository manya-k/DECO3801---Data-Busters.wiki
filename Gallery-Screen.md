* A **read-only visual timeline** of a play session: each grid tile is a decision’s **image + year**; clicking opens a **modal** with bigger image + details.
* Pulls items from **`/api/gallery/<session_id>?include_pending=true`** (Django view shown below).
* **No client-side pagination** (page scrolls), **compact dense grid**, **lazy images**, **modal viewer**.

---

## Component API (React)

```tsx
export default function Gallery({ sessionId?: string | number })
```

* `sessionId` (optional): can be supplied by parent; otherwise the component:

  1. tries to parse it from `window.location.pathname` (`/gallery/:id`),
  2. then falls back to `localStorage.getItem("sessionId")`.
* Uses an Axios instance (`api`) with `baseURL`; derives `BACKEND_ORIGIN` and ensures `/media/...` paths become absolute.

```js
const BACKEND_ORIGIN = api.defaults.baseURL.replace(/\/api\/?$/, "");
const toAbs = (u) => (u && u.startsWith("/media/")) ? BACKEND_ORIGIN + u : u;
```

---

## Data Flow (end-to-end)

1. **Resolve `sessionId`** → `useEffect` fetches `GET /gallery/{sessionId}?include_pending=true`.
2. Response JSON → `items` array (completed or pending turns).
3. **Render grid** of small tiles:

   * **Image** if available; else “No image”.
   * **Year badge** in the corner; (decision text hidden in card, shown in modal).
4. **Click a tile** → set `active` → show **modal** with full image, year, decision, scenario.
5. **Click backdrop/close** → `active = null`.

---

## Backend Contract (Django)

**Endpoint:** `/api/gallery/<int:session_id>?include_pending=true|false`
**Fields per item** (client expects these):

```
{
  "year": 2035,
  "turn_id": 42,
  "option_id": 777,               // null if pending
  "option_label": "A",            // optional
  "option_text": "Adopt policy X",
  "scenario": "Contextual scenario text ...",
  "image_url": "/media/....jpg",  // may be null
  "status": "completed" | "pending"
}
```

**Server logic (summary):**

* If the turn had a **chosen option**:

  * Prefer `displayed_image_rel`, unless it’s a **fallback** (static placeholder).
  * If fallback, pick latest **ready** `ImageRender` for that option.
* If **pending** (no choice yet) and `include_pending=true`:

  * Find any **ready** render across both options and use as preview.

> Server ensures `image_url` starts with `/media/...` (via `_to_media_url`), which the client converts to absolute (`toAbs`).

---

## UI / Rendering Details

### Grid (dense, responsive)

* **CSS Grid** with `auto-fit` + `minmax(var(--tile), 1fr)` for automatic column count.
* **Square tiles** via `aspect-ratio: 1 / 1`; images are `object-fit: cover`.
* Down-scale `--tile` via media queries to keep up to ~10 columns on large screens.

```css
.gal-grid {
  --tile: 96px; --gap: 6px;
  display: grid;
  gap: var(--gap);
  grid-template-columns: repeat(auto-fit, minmax(var(--tile), 1fr));
}
.gal-thumb { aspect-ratio: 1/1; object-fit: cover; }
```

### Cards

* Button wrapper for **clickability**.
* Subtle **hover lift** + shadow.
* **Year badge** absolute-positioned for readability on any image.

### Images

* `loading="lazy"` to defer off-screen tiles.
* Empty placeholder if no image yet (pending/no render).

### Modal

* Fixed full-screen overlay; centered panel with CSS grid: **image (left)** | **content (right)**.
* On narrow screens, it stacks: image → title → decision → scenario.

---

## Accessibility (baseline)

* **Buttons** for tiles → keyboard focusable; enter/space will open modal.
* Modal **close button** has `aria-label="Close"`.
* Backdrop click dismisses; you can add **Escape key** support:

```js
useEffect(() => {
  if (!active) return;
  const onEsc = (e) => e.key === "Escape" && setActive(null);
  window.addEventListener("keydown", onEsc);
  return () => window.removeEventListener("keydown", onEsc);
}, [active]);
```

**Reference:**
WAI-ARIA Authoring Practices – Dialog (Modal)
[https://www.w3.org/WAI/ARIA/apg/patterns/dialogmodal/](https://www.w3.org/WAI/ARIA/apg/patterns/dialogmodal/)

---

## Performance & Robustness

* **Lazy images** reduce initial bandwidth.
  MDN: `loading` attribute → [https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img#attr-loading](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img#attr-loading)
* **Absolute media URLs** avoid mixed origins/CORS problems for `<img src>`.
* **No inner scroll** for the grid; page handles scrolling → better perf on long lists.
* **Try/catch** around network? (Optional) You can add an error state:

```js
const [error, setError] = useState(null);
useEffect(() => {
  if (!sessionId) return;
  setLoading(true); setError(null);
  api.get(`/gallery/${sessionId}?include_pending=true`)
    .then(res => setItems(res.data.items || []))
    .catch(err => setError(err?.message || "Failed to load gallery"))
    .finally(() => setLoading(false));
}, [sessionId]);
```

---

## Security & Content Safety

* Images come from your backend; if you ever render **user-generated HTML**, sanitize it (you aren’t here—good).
* If you add **download** or **share** later, consider signed URLs or auth.

---

## Extensibility (common asks)

* **Filter by status** (completed/pending) — add a small toolbar to filter `items`.
* **Keyboard navigation** in modal (← → to next/prev item).
* **Preload** neighboring images when modal opens (smoother next/prev).
* **Infinite scroll** / pagination if sessions can be huge (server support needed).
* **SSR compatibility** — replace `window.location` parsing with React Router `useParams()`.

```js
// If you move to router params:
import { useParams } from "react-router-dom";
const { id } = useParams(); // string
```

---

## Styling Touches (futuristic/museum-kiosk vibe)

* Keep **high-contrast year badge** (`rgba(0,0,0,.55)` + white text + shadow).
* Leave `decision` hidden on card; keep it for **modal detail**, not grid clutter.
* **Focus ring** for `.gal-card:focus-visible` for keyboard users.

```css
.gal-card:focus-visible {
  outline: 2px solid #7b00ff; outline-offset: 2px;
}
```

---

## Testing Checklist

* Loading → Empty → Data states.
* Mixed items: **completed** with real image; **pending** with (optional) preview.
* Very long **scenario** text → overflow scroll inside modal.
* Tiny and huge screens (≤360px width, ≥4K).
* Slow network: verify layout isn’t janky while images stream in.
* Modal dismissal: click backdrop, close button, (optional) `Esc`.

---

---

## Snippets

**Convert relative `/media/...` → absolute:**

```js
const BACKEND_ORIGIN = api.defaults.baseURL.replace(/\/api\/?$/, "");
const toAbs = (u) => (u?.startsWith("/media/") ? BACKEND_ORIGIN + u : u);
```

**Map items to tiles:**

```jsx
<div className="gal-grid">
  {items.map((g) => (
    <button key={`${g.turn_id}-${g.option_id}`} className="gal-card" onClick={() => setActive(g)}>
      {g.image_url
        ? <img className="gal-thumb" loading="lazy" src={toAbs(g.image_url)} alt={g.option_text || `Year ${g.year}`} />
        : <div className="gal-thumb gal-thumb--empty">No image</div>}
      <div className="gal-meta"><div className="gal-year">{g.year}</div></div>
    </button>
  ))}
</div>
```

**Modal (with Esc support):**

```jsx
useEffect(() => {
  if (!active) return;
  const onEsc = (e) => e.key === "Escape" && setActive(null);
  window.addEventListener("keydown", onEsc);
  return () => window.removeEventListener("keydown", onEsc);
}, [active]);
```