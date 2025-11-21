# Free Scribe

Free Scribe is a browser-based React application that records or uploads audio clips and converts them to text via the Whisper automatic speech recognition pipeline powered by `@xenova/transformers`. The transcription work happens inside a Web Worker so that the main UI thread remains responsive.

## Features

- Record audio with the browser microphone or upload a file.
- Stream transcription progress, partial results, and final captions back to the page.
- Visual status indicators (loading/downloading/transcribing) while the worker processes audio.
- Uses Whisper models (default `Xenova/whisper-tiny.en`) hosted on Hugging Face.

## Getting started

Prerequisites: Node.js 18+ and npm.

```bash
npm install
```

### Running locally

```bash
npm run dev
```

Open `http://localhost:5173` (or the port Vite prints) to use the UI. The worker dynamically loads the model from Hugging Face, so be sure your network allows fetching from `https://huggingface.co/`.

## Project structure highlights

- `src/App.jsx` – main layout that switches between home, file upload, and transcription results states.
- `src/components/FileDisplay.jsx` – handles audio input, form submission, and reset actions.
- `src/components/Transcribing.jsx` – renders a progress indicator while the worker is busy.
- `src/utils/whisper.worker.js` – initializes the Transformer pipeline inside a worker, handles downloads, chunk callbacks, and posts transcribed segments back to the UI.
- `src/utils/presets.js` – shared message types/constants for worker/UI communication.

## Notes

- The worker is set to allow remote Hugging Face models; if you want to cache or ship models locally, adjust `env.allowRemoteModels`, `env.localModelPath`, or other settings in `src/utils/whisper.worker.js`.
- The Web Worker uses streaming callbacks from `pipeline(..., chunk_callback, callback_function)` so partial transcriptions appear live.

## Testing/helpful commands

- `npm run dev` – start the dev server with hot reload.
- `npm run build` – produce a production bundle via Vite.
- `npm run lint` – run ESLint across the repo.
