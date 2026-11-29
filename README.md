# SoundFlow

Your local YouTube playlist cockpit — curate playlists, play them in a dedicated desktop player, theme the UI, and optionally drive everything with **on-device voice** or a **local LLM**.

**[Download the latest installer →](https://github.com/dgrantfbb/SoundFlow-Releases/releases/latest)**

> **Source code is not published here.** This repository hosts Windows/macOS installers, release notes, and product docs only.

---

## What you get

| Feature | What it does |
|---------|----------------|
| **YouTube playlists** | Create, rename, open, and manage playlists; queue tracks with shuffle and repeat |
| **Dedicated player** | Play / pause / stop / next / previous with YouTube embed or API player |
| **Import** | Drag-and-drop YouTube links; optional Chrome extension bulk import |
| **Themes** | Preset palettes and custom colors saved on your machine |
| **Voice (“Hey Max”)** | Wake-word + speech commands for transport (on-device models) |
| **Local AI** | Suggestions and playlist agent via LM Studio / Ollama / similar (localhost) |
| **Remote control** | QR pairing — control from phone/browser; Play on **PC**, **Phone**, or **Both** |
| **Backup** | Export / import / restore local library JSON from Config |
| **Offline-first** | Library stays in a local SQLite database — no cloud account required |

Playback is **YouTube-centric** (embeds). Audio is not re-streamed through a server; each device that plays uses YouTube itself.

---

## How the player works

1. **Install & launch** SoundFlow on Windows or macOS.
2. **Create or open a playlist** from the player UI.
3. **Add tracks** — drop a YouTube URL onto the app, use Suggestions / YouTube search (desktop), or the Chrome extension.
4. **Play** — the stage shows the current video; the footer is transport (play, pause, next, shuffle, repeat, volume, theme, remote, voice).
5. **Queue** — the playlist panel is your queue; click a row to jump; shuffle/repeat follow the footer controls.

Data lives under your user profile (`soundflow.db`). Closing the app keeps your library.

### First-run checklist

1. Allow the app through Windows / macOS if prompted (Gatekeeper / SmartScreen).
2. Create a playlist and add at least one YouTube link.
3. Optional: open **Config** for AI base URL, backup, and database tools.
4. Optional: enable the **microphone** in the player footer for voice (System Settings → Microphone on macOS).

---

## Download

See **[Releases](https://github.com/dgrantfbb/SoundFlow-Releases/releases/latest)** for the latest installers:

- **Windows:** `SoundFlow-Setup-*.exe`
- **macOS:** `SoundFlow-*.dmg`

### System requirements

- **Windows 10/11 (64-bit)** for the published `.exe`, or **macOS** for the published `.dmg`
- Network access for YouTube playback
- Microphone permission if you use voice
- Optional: a local OpenAI-compatible server (LM Studio, Ollama, etc.) for AI / NLU

---

## Features in detail

### Playlists & library

- Create, rename, delete, and switch playlists
- Songs store title, artist, YouTube URL/id, thumbnail, order
- Duplicate YouTube IDs are detected before add
- Config: backup, restore, export/import JSON, reset database

### Playback

- YouTube IFrame / API player engines (toggle in the stage)
- Transport: play, pause, stop, previous, next
- Shuffle on/off, repeat off / one / all
- Volume and mute
- “Now playing” title and queue highlighting

### Import

- **Drag-and-drop** YouTube links onto the shell
- **Suggestions** page — AI or manual discovery, then add to a playlist
- **Chrome extension** (optional) — scrape a YouTube page and POST tracks into a running SoundFlow on `127.0.0.1` (ports `3333+`)

### Themes

- Preset themes and custom color swatches
- Persisted locally; remote control can sync theme to a paired phone UI

### Voice control

1. Click the **mic** in the player footer; allow microphone access.
2. Say **“Hey Max”**, then a command within the listening window.
3. Examples: *play*, *pause*, *next*, *previous*, *shuffle on/off*, *repeat*, *what’s playing*.

Voice runs **on your machine** (wake-word + ASR). Optional **NLU model** and **AI parse** use **localhost-only** LLM servers.

### AI suggestions & playlist agent

In **Suggestions / Config → AI**:

1. Start **LM Studio**, **Ollama**, or another OpenAI-compatible host on localhost.
2. Set **base URL** (e.g. `http://127.0.0.1:1234`) and **model id**.
3. Suggest tracks from the current playlist or a free-text prompt.
4. Optional **agent** can create a playlist and add searched tracks via tools.

Sensitive AI calls are proxied through the desktop app; NLU is locked to loopback.

### Remote control (QR)

1. In the player footer open **Remote** → start / join as host.
2. Scan the QR (same PC via localhost, or phone via optional **ngrok** HTTPS URL).
3. Pick a host player, then **Play on**:
   - **PC** — sound on the desktop host
   - **Phone** — sound on the remote device; host stays silent
   - **Both** — desktop first, then phone mirror
4. **Release** unpairs the phone; **Hard reset** kills the room token.

Remote is **control + optional local YouTube on the phone** — not a house-wide audio re-stream of the PC speakers.

---

## How and where to add models

SoundFlow uses two kinds of “models.” Installers already bundle **on-device voice** assets when built correctly. **LLM / NLU** models are never downloaded by the app — you load them in your own local server.

### 1. On-device voice (wake-word + speech recognition)

Shipped inside the app under the voice assets tree (ONNX via sherpa-onnx):

| Role | Purpose |
|------|---------|
| **KWS** | Keyword spotting — default wake phrase **Hey Max** |
| **ASR** | Offline speech recognition for commands |
| **TTS** | Optional spoken confirmations |

**End users:** use the installer; voice should work after mic permission. If voice is disabled with a “models missing” message, reinstall from the latest Release.

**Developers building from source:** place or download models under `assets/voice/`:

```text
assets/voice/
  kws/     # wake-word
  asr/     # speech recognition
  tts/     # optional
```

```bash
npm run download-voice-assets   # or ensure-voice-assets during build
```

Wake keywords live in `keywords_raw.txt` / `keywords.txt` (token form). Changing the wake phrase is a source/build concern, not a Releases-repo setting.

### 2. Local LLM / NLU (optional)

You add these in **your inference app**, then point SoundFlow at them:

| Setting | Where | Example |
|---------|--------|---------|
| AI base URL | Config → AI | `http://127.0.0.1:1234` (LM Studio) or Ollama host |
| Chat model id | Config → AI / Suggestions | Exact name your server lists |
| Voice NLU model | Player voice strip / settings | Small model that returns **only** JSON `{"intent":"...","slots":{...}}` |
| Optional NLU URL | `voice_slm_base_url` | Overrides AI URL for voice only; still localhost |

**Steps (typical LM Studio):**

1. Install LM Studio; download a chat model (and optionally a smaller model for NLU).
2. Start the local server; note port and model ids.
3. In SoundFlow **Config → AI**, paste the base URL and select/enter the model.
4. For voice NLU: enable **NLU model** in the voice UI and enter that model’s id.

Remote cloud LLM hosts are not required; NLU is restricted to localhost for privacy.

---

## Privacy & trust

- Library and settings stay **local** (no SoundFlow cloud login).
- Voice KWS/ASR run on-device.
- AI/NLU talk to **servers you configure** (prefer localhost).
- Local Express API binds to **127.0.0.1** (extension / browser / remote on the same machine or via your tunnel).

---

## Updates

Download newer installers from [Releases](https://github.com/dgrantfbb/SoundFlow-Releases/releases/latest). Releases may also publish `latest.yml` (Windows) and `latest-mac.yml` (macOS) for electron-updater-style feeds when configured.

---

## License

ISC · Author: Oldmanjitters
