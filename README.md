# OLA Cultural Learning System

Unity AR application for learning about cultural heritage from Vietnam, Taiwan, and Kerala (India). Point the camera at a printed painting or card to track the image, spawn a 3D cultural avatar with interactive floating items, and ask voice questions to an AI guide.

The repository includes the Unity Android (ARCore) app, a Node.js proxy for OpenAI API calls, and a small Streamlit dashboard for gallery viewing and scan logs.  
Download link: https://share.weiyun.com/GrjTQ1Ti  

## Features

- AR image tracking: detects registered paintings and anchors the matching 3D avatar and floating items to the card.
- Voice Q&A with an AI NPC: records a spoken question, sends it to the Node.js proxy, and returns a text reply (with typewriter display) plus audio playback.
- Context-aware replies: attaches the target image and per-artwork lesson/RAG notes from `Assets/Server/rag-docs/` when calling the chat model.
- Four languages (EN, ZH-TW, ML, VI): switches UI text, intro screens, voice-over audio, and fonts (including generated fallback fonts for Traditional Chinese and Malayalam).
- Passport and stamps: unlocks a stamp for each scanned artwork and saves progress in `PlayerPrefs`.
- Interactive floating items: 3D sprites and descriptions pop out from the painting and can be tapped to inspect.
- Short cultural videos: clips covering traditional clothing, festivals, and food for Vietnam, Taiwan, and Kerala.
- Fungus dialogues: triggers localized dialogue blocks with animator sync and voice lines when an image is scanned.
- Editor utilities: scripts under `Assets/Editor/` to generate UI layouts and language font assets.

## Tech Stack

| Component | Stack |
| --- | --- |
| Engine | Unity 6 (`6000.5.0f1`) |
| AR | AR Foundation / ARCore (`com.unity.xr.arcore` 6.5.0), XR Plug-in Management |
| UI | Unity uGUI, TextMesh Pro |
| Dialogue | Fungus (`Assets/fungus-master`) |
| Input | Unity Input System (`com.unity.inputsystem`) |
| Backend proxy | Node.js >= 20 (ESM, no external npm dependencies) |
| AI APIs | OpenAI Chat, Audio Transcription, and TTS |
| Web dashboard | Python, Streamlit, pandas, Plotly |
| Visual effects | Hovl Studio Magic Effects Pack |

## Project Structure

```text
TEEP_New/
├── Assets/
│   ├── AIChat/                        # Voice Q&A controller (AiNpcQuestionController.cs)
│   ├── Scripts/                       # AR tracking, spawners, dialogue triggers, scene loading
│   ├── Editor/                        # Editor-only UI, layout, and font builders
│   ├── Scenes/                        # HomePage, MainPage 30th6, ScanPage
│   ├── Resources/                     # Fallback localization.json, TextData.csv, VoiceOver, OLA_Fonts
│   ├── Server/                        # Node.js OpenAI proxy, rag-docs, and setup guide
│   ├── Audio/  Picture/  Pictures/  Video/ # Media files
│   ├── fungus-master/                 # Bundled Fungus dialogue framework
│   ├── *.cs                           # Localization, passport, stamp, and navigation scripts
│   └── localization.json, Knowledge.json # Multilingual UI text and cultural knowledge data
├── app/UI/                            # UI mockups and DESIGN.md
├── OLA_English_Anonymous_Final_Submission.pdf # Paper submission
├── website/                           # Streamlit dashboard (app.py)
├── gallery_data.json                  # Local JSON store for the dashboard
├── Packages/manifest.json             # Unity packages
├── ProjectSettings/                   # Unity settings
└── requirements.txt                   # Python dependencies for website/app.py
```

Generated folders (`Library/`, `Temp/`, `Logs/`, `UserSettings/`, build outputs, and IDE project files) are ignored in `.gitignore`.

## Setup

### 1. Unity project

1. Install Unity 6 (`6000.5.0f1`) through Unity Hub.
2. Open this folder as a Unity project. Packages will install automatically from `Packages/manifest.json`.
3. Switch the build platform to Android (ARCore) to test on a phone or tablet, or test in the Editor with a webcam.
4. Main scenes in Build Settings:
   - `Assets/Scenes/HomePage.unity`: language and region selection.
   - `Assets/Scenes/MainPage 30th6.unity`: home, explore, and passport tabs.
   - `Assets/Scenes/ScanPage.unity`: AR scanning and AI NPC interaction.

### 2. AI backend proxy

The proxy handles OpenAI requests so the API key stays off the client app. Full deployment steps for Render are in [Assets/Server/README_AI_NPC.md](Assets/Server/README_AI_NPC.md).

```powershell
cd Assets\Server
$env:OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
node .\openai-proxy.mjs
```

The proxy runs on `http://127.0.0.1:8787` with a health check at `/health`.

Environment variables (only `OPENAI_API_KEY` is required):

```text
OPENAI_API_KEY          = your OpenAI API key
OPENAI_CHAT_MODEL       = gpt-4.1-mini
OPENAI_TRANSCRIBE_MODEL = gpt-4o-mini-transcribe
OPENAI_TTS_MODEL        = gpt-4o-mini-tts
OPENAI_TTS_VOICE        = alloy
```

In Unity, set `Server Base Url` on `AiNpcQuestionController` to your local URL for desktop testing, your PC's LAN IP (for example `http://192.168.1.23:8787`) on the same Wi-Fi, or a deployed URL such as Render for Android devices.

### 3. Web dashboard

```powershell
pip install -r requirements.txt
streamlit run website/app.py
```

Run this command from the repository root so `website/app.py` reads and writes the root `gallery_data.json`. The dashboard includes a gallery view, Plotly scan charts, and a guestbook in the same four languages.

## Notes

- Localization: UI strings are stored in `Assets/localization.json` (assigned in `HomePage.unity`, with `Assets/Resources/localization.json` used as a `Resources.Load` fallback). Cultural descriptions are in `Assets/Knowledge.json`. The active language is saved in `PlayerPrefs` under `AppLanguage` (`0` = EN, `1` = ZH-TW, `2` = ML, `3` = VI).
- Reference images: AR target images are configured in `Assets/ReferenceImageLibrary.asset`. Target names must match the names expected by the spawner, video list, and RAG docs.
- Voice-over files: clips in `Assets/Resources/VoiceOver/` are loaded by combining the language prefix (`en`, `cn`, `kl`, `vn`) with the base clip name.
- API key handling: keep `OPENAI_API_KEY` only on the backend server. Do not put it in C# scripts, `PlayerPrefs`, `Resources`, `StreamingAssets`, or built APKs.

## Docs

- [Assets/Server/README_AI_NPC.md](Assets/Server/README_AI_NPC.md): backend proxy setup, Render deployment, and Unity component wiring.
- [app/UI/DESIGN.md](app/UI/DESIGN.md): UI design notes (colors, typography, spacing, and components).

## Third-Party Assets

- [Fungus](https://fungusgames.com/): open-source Unity dialogue framework (see `Assets/fungus-master/LICENSE`).
- Hovl Studio: Magic Effects Pack.
- Fonts: EB Garamond, Inter, Noto Sans Display, Noto Serif TC, Noto Serif Malayalam.
