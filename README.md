# Coachi (کوچی) — Your Semi Personal Trainer

**Coachi watches your workout through the camera and helps athletes do every rep the correct way** — like a semi personal trainer in your pocket.

On-device AI form coach using MediaPipe Pose (33 pts), Hand (21 pts) & Face Mesh (478 pts) Landmarkers, with Lite / Full / Heavy pose precision models:

- Real-time biomechanical form cues & form-reactive skeleton coloring
- Squat, Overhead Press, Jumping Jacks, and Finger-Tracked Wave modes
- Live ROM (range-of-motion) progress bar, optional rep chime, shoulder balance check
- Post-set coach report: KPI tiles (Speed/Tempo, Form Accuracy, ROM Completion, L/R Symmetry) and biomechanical charts (per-rep accuracy, tempo, radar profile, joint-angle curve)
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
- MediaPipe Tasks Vision (Pose + Hand + Face Landmarker) loaded from CDN
- Mobile-first; front (mirror) or back camera
