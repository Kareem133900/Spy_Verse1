# VIDORA — Universal Video Downloader

A real, working video downloader web app. Paste a link → the engine analyzes it → pick a quality/format → the file streams directly to your device. No sign-up, no installs, no dashboard.

## How it works

```
User pastes URL
   │
   ▼
POST /api/analyze ──► SSRF validation ──► platform detection
   │                                        ├─ direct media file? → HEAD probe + ffprobe
   │                                        ├─ known platform?   → yt-dlp --dump-json
   │                                        └─ generic page?     → og:video / <video> / JSON-LD scrape
   ▼
Metadata + real quality/format options (only what the source provides)
   │
   ▼
POST /api/download ──► yt-dlp streams to stdout (ffmpeg merges audio+video)
                       or direct-file proxy streams the bytes
   ▼
Browser saves the file (live progress: bytes / % / speed)
```

## Supported sources (all verified against the bundled engine)

| Source | Engine |
|---|---|
| YouTube, TikTok, Instagram, Facebook, X, Vimeo, Reddit, Pinterest, Dailymotion, Twitch, Threads, LinkedIn, SoundCloud | yt-dlp (1,700+ extractors total) |
| Direct MP4 / WebM / MOV / MKV / MP3 / M4A / WAV / OGG links | Direct probe + ffprobe |
| Any web page embedding a video (`og:video`, `<video>`, JSON-LD) | HTML extractor |

> Snapchat public links are **not** listed as supported (only Spotlight works in yt-dlp). DRM-protected content is never bypassed.

## Stack

- **Frontend:** Next.js (App Router) + React + TypeScript + Tailwind CSS v4 + Framer Motion + Lucide
- **Backend:** Next.js API routes (Node.js runtime) + yt-dlp + ffmpeg/ffprobe
- **DB:** PostgreSQL via Drizzle ORM (best-effort download log only — no file contents stored)

## Run locally

### 1. System dependencies (required)

```bash
# yt-dlp
curl -L -o /usr/local/bin/yt-dlp https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp
chmod +x /usr/local/bin/yt-dlp

# ffmpeg + ffprobe
sudo apt-get install -y ffmpeg   # Debian/Ubuntu
```

### 2. Environment

```bash
cp .env.example .env   # or create .env with:
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:5432/app_db
```

### 3. App

```bash
npm install
npx drizzle-kit push   # creates download_logs table
npm run build
npm start
```

Open http://localhost:3000

## Configuration (environment variables)

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | — | PostgreSQL connection string |
| `YTDLP_PATH` | `/usr/local/bin/yt-dlp` | Path to the yt-dlp binary |
| `FFMPEG_PATH` | `/usr/bin/ffmpeg` | Path to ffmpeg |
| `FFPROBE_PATH` | `/usr/bin/ffprobe` | Path to ffprobe |
| `YTDLP_MAX_CONCURRENT` | `4` | Max simultaneous yt-dlp processes (extra requests get `SERVER_BUSY`) |
| `YTDLP_ANALYZE_TIMEOUT_MS` | `90000` | Analyze timeout |
| `MAX_FILE_SIZE_BYTES` | `2147483648` (2 GB) | Hard cap for direct files |
| `RATE_LIMIT_ANALYZE_PER_MIN` | `20` | Per-IP analyze limit |
| `RATE_LIMIT_DOWNLOAD_PER_MIN` | `10` | Per-IP download limit |

No API keys are required. If you later want a platform that needs credentials (e.g. a private API), add the key as a server-only env var and read it inside the relevant adapter in `src/lib/downloader/` — never expose it to the client.

## Security

- **SSRF protection:** only `http(s)`, DNS resolution checks against private/reserved ranges (10/8, 172.16/12, 192.168/16, 127/8, 169.254/16, CGNAT, IPv6 ULA/link-local, IPv4-mapped IPv6), every redirect hop re-validated, cloud metadata hosts blocked.
- **No shell injection:** yt-dlp/ffmpeg/ffprobe are spawned with argument arrays — user input is never interpolated into a shell string.
- **Rate limiting** per IP (sliding window), **size caps**, fetch timeouts, HTML parse cap (3 MB).
- **No temp files** for yt-dlp downloads (media streams through stdout); nothing is persisted except an anonymous metadata log row.

## Project structure

```
src/
  app/
    page.tsx                  # single-page UI orchestrator
    api/analyze/route.ts      # POST {url} → metadata + options
    api/download/route.ts     # POST {url, kind, quality, format} → streamed file
    api/health/route.ts       # DB + engine status
  components/                 # Header, UrlForm, ResultCard, Sections, BrandIcons
  lib/
    i18n.ts                   # AR (RTL) / EN (LTR) dictionary
    downloader/
      types.ts                # shared types + error codes
      security.ts             # SSRF validation
      platforms.ts            # platform detection + media extensions
      ytdlp.ts                # yt-dlp engine (analyze + streaming download)
      media.ts                # direct-file probe, ffprobe, web scraping, safe fetch
      analyze.ts              # orchestration pipeline
      rateLimit.ts            # per-IP rate limiter
  db/schema.ts                # download_logs table
```

## Notes

- YouTube may occasionally challenge datacenter IPs ("Sign in to confirm"). The app surfaces this as a clear, retryable error instead of failing silently.
- Playlists are not supported — paste a single video URL.
- Always respect creators' rights and each platform's terms of use.
