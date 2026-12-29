# StudyScribe — free starter prototype

A static Progressive Web App (PWA) for browser-side audio transcription using Transformers.js and the multilingual Whisper Tiny ONNX model.

## Run locally
You need Node.js and a terminal:
1. Put these files in a folder.
2. In that folder run `npx serve .`
3. Open the local address shown by the command in Chrome.
4. Choose an audio file, select its spoken language, and transcribe.

Do not open `index.html` directly as a `file://` URL; modules and service workers need a local web server.

## Publish free
You can publish the files with GitHub Pages from a public repository:
1. Create a GitHub repository named `studyscribe`.
2. Upload all four app files plus this README.
3. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site.
5. Open the published HTTPS site in Chrome on Android → menu ⋮ → Install app / Add to Home screen.

GitHub Pages is free for public repositories, subject to its usage limits and terms.

## Important limitations
- First use needs internet to download the model and library. The model is large; allow the download to finish.
- The app shell is cached as a PWA, but this starter does not bundle the model files for fully offline first-time setup.
- Transcription speed and accuracy depend on the device, recording quality, accents, background noise, and model size.
- Whisper Tiny is a small multilingual model; verify important school notes against the recording.
- This prototype exports TXT and uses the browser print dialog for PDF.
- The audio is decoded and processed in the browser. The model files are fetched from Hugging Face; no audio transcription API is called.
- Use recordings only when you have permission from the people recorded, and follow your school's rules.

## Technology
- Transformers.js: https://huggingface.co/docs/transformers.js
- Model: https://huggingface.co/onnx-community/whisper-tiny
- GitHub Pages: https://docs.github.com/en/pages
