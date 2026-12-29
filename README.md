# Orbit AI — Personal Assistant

A responsive web app that can be installed as a PWA and wrapped as an Android app with Capacitor.

## Features
- Gemini AI chat (bring your own free API key)
- Roman Urdu, Urdu and English conversations
- Public webpage reader powered by Jina Reader
- Local notes and text/CSV/JSON/Markdown knowledge
- Chat history stored in browser local storage
- Responsive mobile-first UI and PWA install support
- GitHub Actions workflow to build a debug Android APK

## Run locally
```bash
npm install
npm run dev
```

## Connect AI
1. Open the app and choose **Settings & API key**.
2. Create a key at https://aistudio.google.com/apikey.
3. Paste it into Settings. It is stored in local browser storage on this device.
4. The app currently uses `gemini-2.5-flash`; check model availability and free quota in Google AI Studio.

## Android APK
Push to `main`, then open GitHub → Actions → **Build Orbit AI Android APK** → Run workflow. Download the `orbit-ai-debug-apk` artifact after the workflow succeeds. This is a debug APK, not a Play Store release-signed APK.

## Deploy web version
The project builds to `dist/`. Deploy that folder to any static host (GitHub Pages, Netlify, Cloudflare Pages). For GitHub Pages, configure the deployment base path if publishing under a repository subpath.

## Important security and limitations
- This is a personal-use starter, not a secure multi-user service. A key stored in browser storage can be extracted by anyone with access to that device/browser. Never commit API keys or use a personal key on a shared public site.
- Free model quotas, model names and provider terms can change. Check the live AI Studio dashboard.
- Web reader can only extract publicly accessible pages; sites with logins, anti-bot protections, paywalls or restrictive CORS may fail.
- Uploaded files are currently parsed locally for text formats. PDF and DOCX extraction are not implemented yet; convert them to TXT or copy their text into a note.
- Chat history and knowledge remain in local browser storage; there is no cloud sync or account system yet.
- A public launch should use a server-side API proxy, authentication, rate limits, encrypted storage and explicit consent before processing private data.
