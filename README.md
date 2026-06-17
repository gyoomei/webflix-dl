# 🎬 WEBFLIX Downloader

Download film & series dari WEBFLIX langsung ke HP.

## Cara Pakai

1. Buka [WEBFLIX Downloader](https://gyoomei.github.io/webflix-dl/)
2. Paste link film (contoh: `http://43.156.122.76:8080/movie/swapped-2026`)
3. Pilih kualitas (1080p / 720p / 480p)
4. Tap **Download**
5. File otomatis ter-download ke HP ✅

## Arsitektur

```
┌─────────────────────┐        ┌──────────────────────────┐
│   GitHub Pages      │  SSE   │   VPS Backend (Node.js)  │
│   (Frontend HTML)   │◄──────►│   port 8080              │
│   gyoomei.github.io │        │   ffmpeg + HLS parser    │
└─────────────────────┘        └──────────────────────────┘
```

- **Frontend**: Static HTML di GitHub Pages (UI mobile-friendly)
- **Backend**: Node.js server di VPS (download & convert HLS → MP4 via ffmpeg)
- **Protocol**: Server-Sent Events (SSE) untuk progress real-time

## Fitur

- ✅ Auto-detect movie/series dari URL
- ✅ Pilih kualitas: 1080p / 720p / 480p
- ✅ Download subtitle otomatis
- ✅ Progress real-time via SSE
- ✅ Poster film dari TMDB
- ✅ Mobile-first responsive UI
- ✅ Glassmorphism dark theme
- ✅ Auto-cleanup file temporary

## Stack

- Frontend: Vanilla HTML/CSS/JS (zero dependencies)
- Backend: Node.js + ffmpeg
- Hosting: GitHub Pages + VPS

## License

MIT
