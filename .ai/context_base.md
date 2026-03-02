# Content Factory — AI-Powered Influencer Content Automation Platform

## What Is This Project?
Content Factory is a fully automated content creation platform for influencers. It takes a content brief (or generates one from a simple prompt) and produces ready-to-publish social media content: images, videos, carousels, stories, and reels — with captions, hashtags, and platform-specific formatting — all without manual design work.

## Core Automation Pipeline
```
Brief Intake (Telegram/Web/API)
  → AI Content Strategy (GPT-4o: briefs, scripts, captions, hashtags)
  → AI Image Generation (GPT Image 1 / Stability AI)
  → Design Mockups (Photopea via Playwright: PSD templates, smart object replacement)
  → Video Production — Dual Pipeline:
      A) Creatomate (template-based branded content)
      B) Higgsfield AI (Soul: text2image, DoP: image2video, Speak v2: lip-sync avatar)
      → FFmpeg (merge, overlay, compress)
  → Image Processing (sharp: resize per platform, watermark, format conversion)
  → Background Removal (rembg: self-hosted, free)
  → Browser Automation (Playwright: ChatGPT web, platform scraping, visual verification)
  → Multi-Platform Publishing (Meta Graph API, TikTok, YouTube)
  → Analytics & Reporting (engagement tracking, performance dashboards)
```

## Tech Stack
- **Orchestration**: n8n (self-hosted Docker) — workflow engine connecting all services
- **Backend**: Node.js 20+ / TypeScript (API server, Photopea automation, sharp processing)
- **AI Text**: OpenAI gpt-4o-mini (volume: captions, hashtags) + gpt-4o (quality: briefs, scripts)
- **AI Images**: OpenAI gpt-image-1 (primary) + Stability AI Stable Image Ultra (variety)
- **Design Automation**: Photopea (Docker self-hosted) + Playwright (headless browser control)
- **Video — Template-Based**: Creatomate API (branded content, text animations, product showcases)
- **Video — AI Avatar**: Higgsfield AI (Soul, DoP, Speak v2 — lip-sync talking-head, cinematic scenes)
- **Video — Post-Processing**: FFmpeg (merge clips, overlays, compress, format conversion)
- **Browser Automation**: Playwright (Photopea control, ChatGPT web, platform scraping, visual QA)
- **Image Processing**: sharp (Node.js) for resize/crop/watermark/format
- **Background Removal**: rembg (Python, self-hosted)
- **Database**: PostgreSQL 16 (content library, templates, schedules) + Redis 7 (job queue, cache)
- **Publishing**: Meta Graph API v21.0, TikTok Content Posting API, YouTube Data API v3
- **User Interface**: Telegram Bot (primary) + Next.js web dashboard (secondary)
- **Storage**: S3-compatible (MinIO self-hosted or AWS S3) for assets
- **Monitoring**: Grafana + Prometheus

## Key Design Decisions
1. **Playwright as PRIMARY access to ChatGPT + Higgsfield** — browser automation logs into web UIs, uses all features via DOM interaction, downloads results. API is FALLBACK only. Saves cost (ChatGPT Plus $20/mo flat vs per-image API costs) and unlocks full 53-tool Higgsfield web UI
2. **n8n as orchestrator** — visual workflow builder, 400+ integrations, self-hosted = free
3. **Photopea over Canva API** — full PSD support, smart object replacement, pixel-level control, free
4. **Creatomate over Remotion** — faster to production, visual template editor, no React required
5. **rembg over remove.bg** — unlimited free processing, self-hosted, no API costs
6. **Telegram Bot as primary UI** — influencers live on their phones, instant access, no app install
7. **Dual-access pattern everywhere** — Playwright (primary, cheaper) → API (fallback, reliable) for ChatGPT and Higgsfield

## Repository Structure
```
content-factory/
├── .ai/                        # AI agent context
├── docker-compose.yml          # All services (n8n, Photopea, rembg, PostgreSQL, Redis, MinIO)
├── packages/
│   ├── api/                    # NestJS backend API
│   ├── bot/                    # Telegram bot
│   ├── web/                    # Next.js dashboard
│   ├── photopea-worker/        # Puppeteer + Photopea automation
│   ├── video-worker/           # Creatomate + FFmpeg pipeline
│   ├── image-processor/        # sharp + rembg integration
│   └── shared/                 # Shared types, utils, platform SDK
├── n8n-workflows/              # Exported n8n workflow JSONs
├── templates/
│   ├── psd/                    # Photopea PSD templates (smart objects)
│   ├── video/                  # Creatomate video templates
│   └── presets/                # Platform-specific export presets
├── scripts/                    # Setup, seed, migration scripts
└── docs/                       # Architecture docs, API docs
```
