# Cúpla Focal

A single-page web app for practising 16 Irish conversation questions (Ulster dialect).

- Auto-plays each question via [abair.ie](https://www.abair.ie/) TTS (Trinity College Dublin).
- Records your spoken answer and transcribes it via abair's Irish ASR.
- Choose "in order" or "random", and toggle whether the question text is shown while playing.
- All 16 question audios are pre-cached to `localStorage` on first load.

## Run locally

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000>. Microphone requires HTTPS or `localhost`.

## Hosting

Static single file — works on GitHub Pages.
