<a id="readme-top"></a>

<div align="center">

<h1>WhatsApp Web Export Viewer</h1>

<p><b>A client-side viewer that rebuilds the WhatsApp Web interface from your exported chat ZIP files.</b><br/>
No server and no uploads: chats and media stay in the browser, with an encrypted local cache behind a password lock.</p>

<p>
  <a href="https://siddhu-123.github.io/whatsapp-clone/"><b>Live app</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&amp;logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&amp;logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/status-complete-brightgreen" alt="Status: complete" />
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT" />
</p>

</div>

<p align="center"><img src="docs/screenshots/upload-screen.png" alt="WhatsApp Web Export Viewer upload screen" width="900" /></p>

## Highlights

- **Entirely client-side.** The app is static HTML, CSS and TypeScript; no chat text, contact names or media are sent anywhere.
- **Handles single chats and bundles.** Drag in one chat ZIP, or link a master `whatsapp_exports.zip` containing many chat ZIPs. Android and iOS text formats and both 12/24-hour times are parsed.
- **Password-protected cache.** PBKDF2 (300,000 iterations) derives an AES-GCM 256 key that verifies the password; parsed chats are encrypted before they go to IndexedDB.
- **Media stays on demand.** A linked file is remembered through the File System Access API, and media is read from the ZIP in memory only when opened, so it does not add copies on disk.
- **Defensive archive parsing.** Entry names are sanitised to block path traversal, zip-slip and control characters.

## Features

- **Authentic chat layout**: green outgoing bubbles, checkmarks, doodle wallpaper and per-contact colours.
- **ZIP import**: drag and drop one chat ZIP, or link a master `whatsapp_exports.zip` that contains many chat ZIPs.
- **Voice notes**: plays `.opus` recordings with an amplitude waveform, scrubbing and 1× / 1.5× / 2× speed.
- **Media lightbox**: full-screen photos, stickers and videos with zoom, download and "Show in chat".
- **Global file search**: one index across every chat with filters for photos, videos, audio and documents.
- **Manage storage view**: storage bar plus a per-chat breakdown of messages, photos, videos, voice notes and documents.
- **Password lock screen**: PBKDF2 (300,000 iterations) derives an AES-GCM 256 key that verifies the password; optional auto-lock after 1, 15 or 60 minutes.
- **Local persistence**: remembers a linked file through the File System Access API, and caches parsed chats in IndexedDB encrypted with the session key.
- **Responsive layout** for desktop two-column, tablet split view and mobile with a slide-in contact drawer.

## How it works

```mermaid
flowchart LR
  A["Chat ZIP or master archive"] --> B["JSZip parser"]
  B --> C["Sanitize entry names"]
  C --> D["Android and iOS text parser"]
  D --> E["Parsed chats in memory"]
  F["Password"] --> G["PBKDF2 300000 iterations"]
  G --> H["AES-GCM 256 session key"]
  H --> I["Encrypted IndexedDB cache"]
  E --> I
  I --> J["React chat and media views"]
```

A chat ZIP, or a master archive of chat ZIPs, is opened with JSZip. Entry names are reduced to a safe leaf name before any file is read, then the chat text parser handles both Android and iOS exports. The parsed chats are cached in IndexedDB, encrypted with a key derived from the password using 300,000 PBKDF2 iterations. The same session key drives the lock screen and optional auto-lock. Media blobs are resolved from the archive on demand rather than copied to disk.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| ZIP parsing (single and master archive) | ✅ Done | `JSZip`, path sanitising |
| Android and iOS chat text parsing | ✅ Done | Both date formats, 12/24-hour times |
| Chat list and message view | ✅ Done | System messages and media placeholders |
| Voice note player | ✅ Done | Waveform, scrub, speed control |
| Media lightbox | ✅ Done | Zoom, download, jump to message |
| Global file and media search | ✅ Done | Category filters |
| Manage storage view | ✅ Done | Per-chat breakdown, estimated media sizes |
| Password lock and auto-lock | ✅ Done | PBKDF2 + AES-GCM verification |
| Encrypted local chat cache | ✅ Done | IndexedDB, key from session |
| File System Access re-link | ✅ Done | Chromium browsers only |
| GitHub Pages deploy workflow | ✅ Done | `.github/workflows/deploy.yml` |

## Quick start

Requires Node.js 22+.

1. Clone and run the dev server:

```bash
git clone https://github.com/Siddhu-123/whatsapp-clone.git
cd whatsapp-clone
npm install
npm run dev
```

2. Open `http://localhost:5173`, then either click **Link Mac Zip File** (Chromium browsers, remembers the file) or drag a ZIP onto the page. Set a password when prompted, and unlock.

3. Build for production:

```bash
npm run build   # static output in dist/
```

Pushes to `main` deploy through `.github/workflows/deploy.yml`. In the repository settings, set **Pages → Source** to **GitHub Actions**.

## How to export your chats

**Android**: open the chat → ⋮ → More → Export chat → include or exclude media → save the `.zip` or share it to yourself.

**iPhone**: open the chat → tap the contact or group name → Export Chat → Attach Media → Save to Files → move the `.zip` to your computer.

**Many chats at once**: put every chat ZIP into a folder named `whatsapp_exports`, compress that folder to `whatsapp_exports.zip`, and load the bundle. The app extracts every conversation inside it.

## Privacy

- The app is static HTML, CSS and TypeScript. No chat text, contact names or media are sent anywhere.
- Media is read from the ZIP in memory only when opened, so it does not add copies on disk.
- The parsed-chat cache is encrypted with the session key before it is stored in IndexedDB.
- Archive entry names are sanitised to block path traversal and control characters.

<details>
<summary><b>Project structure</b></summary>

```
src/
  App.tsx                  app shell, unlock and auto-lock handling
  components/
    Sidebar/               chat list, global file search
    Chat/                  chat view, message bubbles, contact drawer
    Media/                 voice note player, media lightbox
    Settings/              manage storage view
  services/                ZIP and chat parsers, crypto, storage estimates
  types/chat.ts            chat, contact and security types
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| UI | React 19, TypeScript, Vite 8 |
| Styling | Tailwind CSS 4, lucide-react icons |
| Archives | JSZip for archives, `idb-keyval` for IndexedDB |
| Security | Web Crypto API (PBKDF2 + AES-GCM 256) |
| File access | File System Access API for the linked archive |

## Credits

A companion Chrome extension, **Secret Password Generator**, generates deterministic 12-character passwords locally with PBKDF2.

## License

[MIT](LICENSE)

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
