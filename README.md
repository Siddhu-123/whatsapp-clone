# WhatsApp Web Export Viewer

> A client-side viewer that rebuilds the WhatsApp Web interface from your exported chat ZIP files, with no server and no uploads.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

[Live app](https://siddhu-123.github.io/whatsapp-clone/)

## At a glance

| | |
|---|---|
| **What** | Read exported WhatsApp chats and media in a familiar WhatsApp Web layout |
| **Stack** | React 19, TypeScript, Vite, Tailwind CSS 4, JSZip, Web Crypto |
| **Status** | Complete |
| **Run it** | `npm install && npm run dev` |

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

## How to export your chats

**Android**: open the chat → ⋮ → More → Export chat → include or exclude media → save the `.zip` or share it to yourself.

**iPhone**: open the chat → tap the contact or group name → Export Chat → Attach Media → Save to Files → move the `.zip` to your computer.

**Many chats at once**: put every chat ZIP into a folder named `whatsapp_exports`, compress that folder to `whatsapp_exports.zip`, and load the bundle. The app extracts every conversation inside it.

## Quick start

Requires Node.js 22+.

```bash
git clone https://github.com/Siddhu-123/whatsapp-clone.git
cd whatsapp-clone
npm install
npm run dev
```

Open `http://localhost:5173`, then either click **Link Mac Zip File** (Chromium browsers, remembers the file) or drag a ZIP onto the page. Set a password when prompted, and unlock.

### Build and deploy

```bash
npm run build   # static output in dist/
```

Pushes to `main` deploy through `.github/workflows/deploy.yml`. In the repository settings, set **Pages → Source** to **GitHub Actions**.

## Privacy

- The app is static HTML, CSS and TypeScript. No chat text, contact names or media are sent anywhere.
- Media is read from the ZIP in memory only when opened, so it does not add copies on disk.
- The parsed-chat cache is encrypted with the session key before it is stored in IndexedDB.
- Archive entry names are sanitised to block path traversal and control characters.

## Project structure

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

## Tech stack

- React 19 + TypeScript + Vite
- Tailwind CSS 4
- JSZip for archives, `idb-keyval` for IndexedDB
- Web Crypto API (PBKDF2 + AES-GCM 256)
- File System Access API for the linked archive
- lucide-react icons

## Credits

The original README links a companion Chrome extension, **Secret Password Generator**, which generates deterministic 12-character passwords locally with PBKDF2.

## License

[MIT](LICENSE)
