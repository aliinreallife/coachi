# Coachi — Your Semi Personal Trainer (کوچی — مربی همراه شما)

**Coachi watches your workout through the camera and helps you do every rep the correct way** — like a semi personal trainer standing next to you.

Point your phone/laptop camera at yourself and Coachi draws your live 33-point body skeleton on top of the video (MediaPipe Pose Landmarker, running entirely on-device), so you can check your form in real time:

- **Live skeleton overlay + joint angles** — see exactly how your arms/legs are moving
- **Shoulder balance HUD** — flags when your shoulders tilt out of level
- **Rep counter** — counts jumping jacks and squats automatically
- **Bilingual UI (Persian / English)**, demo poses (no camera needed), 4 skeleton styles, snapshot export
- **Private by design** — pose detection runs in the browser; your camera video never leaves your device

🔗 **Live demo:** https://getcoachi.vercel.app
> The short `coachi.vercel.app` name belongs to an unrelated mentorship site, so Coachis live app is hosted at `getcoachi`.

## Run locally

It's a zero-build static app — just serve the folder over HTTPS or localhost (camera access needs a secure context):

```bash
npm run dev        # npx serve .
# or simply open index.html via any static server / Live Server
```

## Deploy to Vercel

```bash
vercel --prod
```

Camera access (`getUserMedia`) works automatically over Vercel's HTTPS URL. Pushing to this repo also deploys automatically once the Vercel Git integration is connected.

## Tech

- Single-file static web app (`index.html`), Tailwind via CDN
- [MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) (`@mediapipe/tasks-vision`) loaded from CDN — no build step, no backend
- Mobile-first, works with front (mirror) or back camera
