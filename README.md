# JARVIS — Personal AI Assistant

Personal-use web/PWA and Android app with AI chat, voice input/output, Android intent shortcuts, public webpage reading and local text knowledge.

## AI setup
Create a Gemini API key at https://aistudio.google.com/apikey and add it in JARVIS Settings. A compatible free-tier quota may be available; quotas and model availability can change. The key is stored in browser local storage, so this is for personal testing only.

## Voice and Android actions
Tap the microphone while the app is open to dictate a command. Voice recognition depends on Android WebView/browser support and microphone permission. Optional spoken AI replies use device text-to-speech.
Supported command shortcuts include:
- "Play [song]" — opens YouTube search for the song; select a result to play.
- "Open YouTube / WhatsApp / Instagram / Facebook / Chrome / Spotify / Maps / Camera / Settings" — sends an Android app intent.
- "Call +countrycode number" — opens the phone dialer with the number; user confirms the call.
- "Set alarm for 6:30 AM" — opens Android Clock alarm UI; user saves it.

These are intent-based shortcuts, not unrestricted device control. JARVIS does not silently read contacts, messages, notifications, files or operate other apps. Always-on background "Hey JARVIS" hotword detection is not implemented; keep the app open and tap the microphone. Android/OEM policies and installed apps can affect intent handling.

## Web and knowledge
The web reader uses Jina Reader to extract text from publicly accessible pages. Login-protected, paywalled or anti-bot pages may fail. Text/Markdown/CSV/JSON notes are stored locally and included in AI context. Chat history and knowledge are not cloud-synced. Avoid submitting sensitive private information to third-party AI services.

## Build Android
GitHub → Actions → **Build JARVIS Android APK** → Run workflow. Download the APK artifact after the run succeeds. This workflow produces a debug APK, not a Play Store-signed release.

## Deploy web
GitHub → Actions → **Deploy JARVIS Web App** → Run workflow. Enable GitHub Pages with GitHub Actions as the source in repository Settings → Pages if required.

## Development
```bash
npm install
npm run dev
npm run build
```
