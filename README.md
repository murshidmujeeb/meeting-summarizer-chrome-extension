# Meeting Summarizer

A Chrome extension that transcribes and summarises meetings inside the browser. The speech and language models run on your own computer, so the meeting audio is not sent to a server.

## How it works

1. The extension captures the meeting tab's audio.
2. Whisper (tiny, English) turns speech into text.
3. Pauses and voice pitch are used to guess when the speaker changes.
4. Qwen 2.5 (1.5B) writes a short, medium or detailed summary.
5. You can export the transcript and summary as a PDF.

## Built with

TypeScript, React, Plasmo, Transformers.js, WebLLM, ONNX Runtime Web, Tailwind CSS

## Limits

- English only.
- The models download the first time you use them, and summaries need a browser with WebGPU.
- Speaker detection is a simple rule, not a trained model, so it makes mistakes.

## Run it

```bash
npm install
npm run dev
```

In Chrome, open `chrome://extensions`, turn on Developer mode, choose **Load unpacked**, and select `build/chrome-mv3-dev`.
