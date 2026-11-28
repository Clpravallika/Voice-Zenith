# Voice-Zenith

**Speak your widow-pension application. Zenith fills the form.**

Zenith is a voice-first assistant for people who cannot read or write, and for educated people who are anxious about getting a government form exactly right. The applicant answers spoken questions in **Hindi, Telugu or English** (the user picks a language on the first screen, and Zenith mirrors it if they switch), Zenith repeats every answer back for confirmation, and at the end produces a ready-to-submit application letter as a PDF.

Built for the Scaler x Wispr Flow **India Runs on Voice** hackathon.

**Live demo:** https://bucolic-seahorse-6c0ced.netlify.app (open in Chrome on a phone and allow the microphone)

## How it works
1. Tap your language (हिन्दी, తెలుగు or English). Zenith greets in it and asks what the person needs.
2. It asks one question at a time: name, husband's name, age, village, district, ration card, bank account, date of husband's passing.
3. After each answer it repeats what it heard. The user says yes or no. Nothing is saved without a spoken yes.
4. After 3 misses it slows down and suggests asking a helper. "Delete everything" works by voice at any time.
5. It reads the full application back, then saves a letter (PDF or copy) the user can take to the office.

Everything runs in the browser. There are **no API keys, no server, no accounts**. Applications stay only on the user's device (localStorage) and can be deleted from inside the app.

## Run it

Without Docker: open `index.html` in Chrome (voice input needs `https` or `localhost`):

```
python3 -m http.server 8080
# then open http://localhost:8080
```

With Docker:

```
docker compose up --build
# open http://localhost:8080
```

or

```
docker build -t zenith .
docker run --rm -p 8080:80 zenith
```

## Tech
- Single-file HTML/CSS/JS, no dependencies at runtime (Google Fonts only).
- Speech in: browser Web Speech API. Speech out: `speechSynthesis`.
- A pure-logic conversation engine (slot filling, yes/no parsing in each language, language mirroring, slow mode, voice corrections).
- Languages are a config array in `index.html` (`ZENITH_LANGS` + `ZENITH_LANG_TEMPLATE`); adding a language means adding one object. English was added this way.
- PDF letter is generated client-side (canvas to PDF, so Indic scripts render correctly).

## Known limits (prototype)
- Voice recognition quality depends on the device and Chrome's speech service. Telugu voice replies need a Telugu text-to-speech voice installed on the phone.
- The letter is a draft for the applicant; it is not submitted to any government portal.

## License
MIT
