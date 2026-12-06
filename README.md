# ToonAI Studio — Zero-budget starter

## Run it
1. Extract `ToonAI-Studio.zip`.
2. Open `index.html` in Chrome on Android or desktop.
3. Enter a topic and press **Generate complete story & scenes**.
4. Press **Play / Render** to preview.
5. Press **Export video**. Keep the browser open and screen awake until rendering finishes.

## What this version does
- Mobile-friendly, client-side website; no server or paid API.
- Generates a scene-by-scene Hindi story from built-in templates.
- Creates a simple 2.5D/vector-cartoon animation at 1280×720 (720p).
- Offers device/browser Hindi speech preview.
- Records the animated canvas to a WebM video using MediaRecorder.

## Important limitations
- This is a working zero-cost prototype, not a full generative-AI 3D animation model.
- Character art is procedural/vector-style and does not yet provide consistent AI-generated character images.
- Browser speech preview is not embedded in the exported video. The exported file has visuals and on-screen Hindi captions.
- Browser support and available storage vary. Android Chrome is recommended; keep the screen awake while exporting.
- Export is WebM, not MP4. MP4 conversion requires a separate encoder/app or a future FFmpeg-based build.
- Daily 6–7 minute output is possible as a client-side render, but it renders in real time and depends on phone performance.

## Deploy free on GitHub Pages
1. Create a GitHub repository named `toonai-studio`.
2. Upload `index.html` and this README.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/root`, then Save.
5. Open the published Pages URL on your phone.

## Next upgrade
A true AI version needs an inference provider or a local GPU for image/video generation and a TTS engine. Free public demos have changing quotas/queues, so they cannot guarantee one full 6–7 minute AI-generated video every day.
