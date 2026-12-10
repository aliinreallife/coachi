# Coachi (کوچی) — Your Semi Personal Trainer

**Coachi watches your workout through the camera and helps athletes do every rep the correct way** — like a semi personal trainer in your pocket.

On-device AI form coach using MediaPipe Pose (33 pts) & Face Mesh (478 pts) Landmarkers, with Lite / Full / Heavy pose precision models:

- Real-time biomechanical form cues & form-reactive skeleton coloring
- Three tracked moves: **Squat (اسکات)**, **Jumping Jacks (پروانه)**, and **Bicep Curls (جلو بازو)** — chosen because all three are easy to track reliably with pose landmarks
- Live ROM (range-of-motion) progress bar, optional rep chime (camera mode only — silent in demo), shoulder balance check
- Stop flow: stop anytime → choose “see the report?” — **Yes** opens the coach report, **No** goes back to move selection on the main screen
- Coach report: KPI tiles (Speed/Tempo, Form Accuracy, ROM Completion, L/R Symmetry) and biomechanical charts (per-rep accuracy, tempo, radar profile with plain-language explanation of every axis, joint-angle curve)
- Full Persian (FA) & English (EN) support
- **Private by design** — pose detection runs entirely in the browser; camera video never leaves your device

🔗 **Live demo:** https://getcoachi.vercel.app
> The short `coachi.vercel.app` name belongs to an unrelated mentorship site, so Coachi's live app is hosted at `getcoachi`.

## Run locally

Zero-build static app — serve the folder over HTTPS or localhost (camera needs a secure context):

```bash
npm run dev        # npx serve .
```

## Deploy to Vercel

```bash
vercel --prod
```

Pushing to this public repo deploys automatically once the Vercel Git integration is connected (Vercel dashboard → Settings → Authentication → add GitHub login connection, then `vercel git connect`).

## Tech

- Single-file static web app (`index.html`) — Tailwind & Chart.js via CDN, no build step, no backend
- MediaPipe Tasks Vision (Pose + Face Landmarker) loaded from CDN
- Mobile-first; front (mirror) or back camera

## Model caching & first-load size

There is **no service worker / offline cache** — models are kept only in the browser's HTTP cache (plus in-memory while the tab stays open, so re-starting the camera in the same session does not re-download):

| Asset | Size | Browser cache |
|---|---|---|
| App page (`index.html`, gzipped transfer) | ~25 KB (112 KB raw) | revalidated each visit (`max-age=0`) |
| Tailwind + Chart.js + MediaPipe JS bundle | ~230 KB gzipped total | 1 year (immutable CDN URLs) |
| MediaPipe WASM engine (first camera start) | ~9.7 MB | 1 year (immutable) |
| Pose model — Lite / Full (default) / Heavy | 5.8 / 9.4 / 30.7 MB | 1 hour, then cheap revalidation (304 if unchanged) |
| Face Mesh model (first camera start) | ~3.8 MB | 1 hour, then revalidation |

So the **first page load is ~0.4 MB**, and **starting the camera the first time downloads ~23 MB more** (WASM engine 9.7 MB + Full pose model 9.4 MB + Face Mesh 3.8 MB) — after that, repeat visits reuse the cache. Removing the old hand/finger model saved another 7.8 MB. A guaranteed offline cache (service worker) can be added later if needed.
