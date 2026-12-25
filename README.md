<div align="center">

# MediaSnap

**Universal Media Downloader & Native iOS Shortcut**

Download 4K video, 320kbps MP3 audio, and original-quality images from 1,000+ platforms — via a clean web interface or directly from the iOS Share Sheet.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-mediasnap--eyhq.onrender.com-0071e3?style=for-the-badge&logo=render&logoColor=white)](https://mediasnap-eyhq.onrender.com/)
[![iOS Shortcut](https://img.shields.io/badge/iOS%20Shortcut-v1.2.0%20(Signed)-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/jaanedobhai/mediasnap/releases/latest)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#-self-hosting)
[![Node.js](https://img.shields.io/badge/Node.js-22+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](#-tech-stack)

[Live Web App](https://mediasnap-eyhq.onrender.com/) · [Install iOS Shortcut](https://mediasnap-eyhq.onrender.com/shortcut.html) · [Releases](https://github.com/jaanedobhai/mediasnap/releases) · [API Reference](#-api-reference)

</div>

---

## Overview

MediaSnap is a self-hosted, high-speed media extraction service powered by `yt-dlp` and `ffmpeg`, paired with an Apple-inspired web UI and an **Apple-signed iOS Shortcut** (`MediaSnap.shortcut`) for one-tap downloads from any iPhone or iPad app.

### Key Features

- **1,000+ Supported Platforms** — YouTube, Instagram, TikTok, Reddit (with audio), X/Twitter, Facebook, Threads, Pinterest, Dailymotion, Vimeo, Twitch, SoundCloud, and more.
- **Format & Quality Selection** — Stream 4K/8K, 1080p, 720p, 480p, 360p MP4 video, 320kbps MP3 audio, M4A audio, or original thumbnails.
- **Native iOS Share Sheet & Siri** — Apple-signed `.shortcut` file that works from any app's Share Sheet or via clipboard fallback, saving videos/images directly to **Photos** and audio to **Files**.
- **Zero-Storage Streaming** — Media is piped directly from `yt-dlp` / `ffmpeg` to the client with chunked transfer encoding; nothing is stored on the server.
- **Apple-Inspired UI** — Built with system SF Pro typography, frosted-glass sticky navigation, automatic light/dark mode (`prefers-color-scheme`), and smooth scroll-reveal animations.

---

## iOS Shortcut Releases

All `.shortcut` releases are signed with Apple's `shortcuts sign --mode anyone` certificate so they install natively on iOS 15+.

| Version | Highlights | Download |
|---|---|---|
| **v1.2.0 (Latest)** | Native `WFWorkflowNoInputBehaviorGetClipboard` for zero-error Share Sheet + Clipboard fallback | [Download MediaSnap-v1.2.0.shortcut](https://github.com/jaanedobhai/mediasnap/releases/download/v1.2.0/MediaSnap-v1.2.0.shortcut) |
| **v1.1.0** | Filmstrip media icon, native action UUID bindings, direct Save to Photos | [Download MediaSnap-v1.1.0.shortcut](https://github.com/jaanedobhai/mediasnap/releases/download/v1.1.0/MediaSnap-v1.1.0.shortcut) |
| **v1.0.0** | Initial Apple-signed iOS Shortcut release | [Download MediaSnap-v1.0.0.shortcut](https://github.com/jaanedobhai/mediasnap/releases/download/v1.0.0/MediaSnap-v1.0.0.shortcut) |

> **One-click install on iPhone:** Open [mediasnap-eyhq.onrender.com](https://mediasnap-eyhq.onrender.com/) in Safari and tap **Add to iPhone & Siri**.

---

## API Reference

### `GET /api/info`
Fetches metadata and available formats for a given media URL.

```bash
curl "https://mediasnap-eyhq.onrender.com/api/info?url=https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

### `GET /api/download`
Streams the requested format directly as a file download.

| Parameter | Description | Example |
|---|---|---|
| `url` | Target media URL (required) | `https://...` |
| `formatId` | `video_best`, `video_1080`, `video_720`, `audio_mp3`, `audio_best`, `thumbnail` | `video_1080` |
| `title` | Optional filename override | `MyVideo` |

### `GET /api/health`
Returns server status along with `yt-dlp` and `ffmpeg` versions.

---

## Self-Hosting

### Docker (Recommended)

```bash
git clone https://github.com/jaanedobhai/mediasnap.git
cd mediasnap
docker build -t mediasnap .
docker run -p 3000:3000 mediasnap
```

### Local Development

**Prerequisites:** Node.js 18+, `yt-dlp`, and `ffmpeg` installed on your `PATH`.

```bash
npm install
npm start
# Server runs at http://localhost:3000
```

### Deploy to Render

This repository includes `render.yaml` and a `Dockerfile` that automatically installs the latest `yt-dlp` and `ffmpeg` on build. Connect your fork on [Render](https://render.com) as a Docker Web Service.

---

## Tech Stack

- **Backend:** Node.js, Express
- **Media Engine:** `yt-dlp`, `ffmpeg`
- **Frontend:** Vanilla HTML5, CSS3 (SF Pro, CSS Variables, `prefers-color-scheme`), ES6+ JavaScript
- **iOS Integration:** Apple Shortcuts (`plistlib` + `shortcuts sign`)
- **Deployment:** Docker, Render

---

<div align="center">
  <sub>Built for personal use. Please respect copyright laws and platform terms of service.</sub>
</div>
