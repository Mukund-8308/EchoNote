# EchoNote

**Your lessons come back when you need them.**

EchoNote is a voice-first academic memory prototype for students. It lets you capture a spoken lesson, save it locally, search your own saved explanations, listen to them, and practise recall with a short quiz.

## Run it

No API keys, backend, package installation, or build step are required.

1. Download or clone this repository.
2. Open `index.html` in a recent version of Google Chrome or Microsoft Edge.
3. Allow microphone access when prompted.
4. Choose a speech language and tap the microphone to record.

For best results, serve the folder from a local static server (microphone access is generally available on `localhost`):

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish on GitHub Pages

1. Create a **public** GitHub repository named `echonote`.
2. Upload `index.html`, `styles.css`, `app.js`, and this `README.md` to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. GitHub Pages will publish the static app at your repository's Pages URL.

## Features

- Browser-native speech-to-text using the Web Speech API (where supported).
- English (India), Telugu, Hindi, and English (US) recognition locale choices.
- Editable transcript and subject field before saving.
- Local memory storage using `localStorage`.
- Keyword-based recall across saved notes.
- Text-to-speech playback using browser speech synthesis.
- Simple revision round based on the user's saved notes.
- JSON export, edit, and delete controls.
- Text input fallback when speech recognition is unavailable.

## Important prototype limitations

- **No cloud sync:** memories stay in the current browser profile on the current device. Clearing browser data can erase them; use Export memories for a backup.
- **Speech support varies:** the Web Speech API is not supported consistently across browsers and operating systems. Chrome/Edge on desktop are recommended. Recognition quality and available languages depend on the browser and its speech service.
- **Mixed-language recognition is not guaranteed:** the locale selector chooses one recognition language at a time. Telugu-English and Hindi-English code-switching may be imperfect.
- **No generative AI yet:** note titles and subject suggestions use lightweight local heuristics; recall is keyword-based, not semantic AI search. The quiz is a basic self-recall aid, not an authoritative assessment.
- **Privacy:** speech recognition may be processed by the browser's speech service. The app itself does not upload or store notes on a server. Do not record other people without their permission.

## Tech stack

Vanilla HTML, CSS, and JavaScript. Browser APIs: Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`), `SpeechSynthesis`, and `localStorage`.

## License

MIT — see `LICENSE`.
