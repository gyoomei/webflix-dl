# 🎬 WEBFLIX Downloader

Download film & series dari WEBFLIX langsung ke HP. **100% client-side** — no server needed.

## Cara Pakai

1. Buka [WEBFLIX Downloader](https://gyoomei.github.io/webflix-dl/)
2. Paste link film (contoh: `http://43.156.122.76:8080/movie/swapped-2026`)
3. Pilih kualitas (1080p / 720p)
4. Tap **Download**
5. File otomatis masuk folder Downloads ✅

## Cara Kerja

```
Browser kamu
    │
    ├─► WEBFLIX API ──► ambil info film + m3u8 URL
    │
    ├─► CDN ──► download semua video segments (parallel)
    │
    └─► Gabungkan jadi .mp4 ──► Save ke Downloads
```

**Zero server.** Semua proses terjadi di browser kamu.

## Fitur

- ✅ 100% client-side (no backend)
- ✅ Pilih kualitas: 1080p / 720p
- ✅ Parallel segment download (cepat)
- ✅ Progress real-time
- ✅ Auto-paste dari clipboard
- ✅ Poster film dari TMDB
- ✅ Mobile-first responsive UI
- ✅ Glassmorphism dark theme

## Stack

- Vanilla HTML/CSS/JS (zero dependencies)
- HLS parsing di browser
- Blob API untuk assembly segments

## License

MIT
