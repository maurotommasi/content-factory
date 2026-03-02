# Content Factory — Strategy Brief v3.1

> Activate with: `--team socialMedia --strategy path/to/STRATEGY.md`

---

## 1. Project Identity

**Project Name**: Content Factory

**One-Line Vision**: A fully automated content creation engine that turns a simple text prompt into ready-to-publish social media content — images, videos, carousels, reels — across all major platforms, powered by AI and zero manual design work.

**Problem Statement**: Influencers and content creators spend 15-25 hours/week on content production: writing captions, designing graphics, editing videos, resizing for each platform, scheduling posts. This is repetitive, expensive ($500-2000/month for freelance designers), and doesn't scale. A solo influencer managing 5 platforms creates the same content 5 times with different dimensions, formats, and character limits.

**Desired Outcome**: 6 months after launch: an influencer sends a Telegram message like "Create a fitness motivation post with sunrise vibes" and receives within 5 minutes: a polished Instagram post (1080x1080), Instagram Story (1080x1920), TikTok-ready video (9:16), YouTube Short thumbnail, carousel variant (up to 10 slides), captions with hashtags per platform — all ready to approve and publish with one tap. Content production time drops from 4 hours/post to 5 minutes. Monthly content output increases 10x.

**Project Type**: Greenfield

**Repository**: `content-factory` (GitHub — to be created under user's account)

---

## 2. Target Audience

**Primary Users**: Solo influencers and micro-influencers (1K-500K followers) managing 3-6 social platforms, moderate technical skill, mobile-first workflow.

**Secondary Users**: Small social media agencies (2-10 person teams) managing 5-20 client accounts, content managers who coordinate multiple creators.

**User Personas**:

| Persona | Role | Pain Points | Goals | Tech Savvy |
|---------|------|-------------|-------|------------|
| Sofia | Fitness Influencer (50K IG) | Spends 3h/day on content; can't afford a designer; same content resized 5 times manually; inconsistent brand look | One-tap content generation; consistent brand aesthetic; post to all platforms at once; batch-create a week of content in 30 min | Med |
| Marcus | Travel Creator (200K multi-platform) | Video editing takes 6h per reel; needs platform-specific formats; captions differ per platform; no time for analytics | Auto-generate short-form video from clips + AI; platform-adapted captions; weekly performance reports | Med |
| Lena | Agency Content Manager (15 clients) | Juggling 15 brand accounts; each has different brand kits; approval chains are messy; scaling = hiring more people | Template system per client brand; batch generation; approval workflows; white-label output | High |
| Jay | Lifestyle Micro-Influencer (8K) | Zero design skills; uses Canva free tier; posts look amateur; can't create video content at all | Professional-looking content with zero design skill; AI does everything; just approve and post | Low |

**Anti-Users**: Large enterprises with in-house creative teams (50+ people), professional video production studios, users who need real-time live streaming tools.

---

## 3. Core Features (Prioritized)

### P0 — Must-Have (Launch Blockers)

| # | Feature | Description | Acceptance Criteria | Complexity |
|---|---------|-------------|--------------------|--------------------|
| 1 | **Telegram Bot Interface** | Primary UI: user sends a text prompt (or voice note transcribed) to a Telegram bot, receives generated content back as media messages with approve/edit/regenerate buttons | Bot responds within 10s with acknowledgment; content delivered within 5 min; inline keyboard for approve/edit/regenerate/publish | L |
| 2 | **AI Content Brief Generator** | GPT-4o takes a simple prompt ("fitness motivation sunrise") and generates a full content brief: concept, mood, color palette, copy for each platform, hashtags, posting time recommendation | Brief generated in < 15s; includes platform-specific captions (IG, TikTok, YT, X, LinkedIn); hashtags ranked by relevance; optimal posting time per timezone | M |
| 3 | **AI Image Generation Pipeline** | Generate images from the content brief using a **dual-access strategy**: (A) **Playwright browser automation** — logs into ChatGPT web UI, sends image generation prompts conversationally, downloads generated images (primary method — leverages ChatGPT Plus subscription, no per-image API cost); (B) **OpenAI API (gpt-image-1)** as programmatic fallback when browser automation is unavailable or for high-throughput batch jobs; (C) **Stability AI API** as secondary fallback. Also supports **Higgsfield Soul 2.0 via Playwright** — navigates to Higgsfield web platform, generates images using Soul 2.0/Nano Banana/Seedream, downloads results. Multiple variants per brief (3-5 options). Supports style presets (minimal, bold, vintage, neon, etc.) | 3 image variants generated per request; < 60s per image via Playwright (< 30s via API); style preset applied consistently; 1024x1024 base resolution; transparent background option; Playwright session reuse for speed; cookie/session persistence between generations | XL |
| 4 | **Photopea Mockup Engine** | Automated PSD template system: load brand-specific PSD templates, replace smart objects with AI-generated images, apply text overlays (captions, watermarks, handles), export at platform-specific dimensions | PSD template loaded in < 3s; smart object replaced correctly; text layers updated; export at 1080x1080 (feed), 1080x1920 (story/reel), 1200x628 (link preview); batch export all sizes in < 10s | XL |
| 5 | **Multi-Platform Image Resizer** | Automated export pipeline: take one master image and produce correctly sized, formatted, compressed versions for Instagram (feed, story, reel cover), TikTok, YouTube (thumb, banner), X/Twitter, LinkedIn, Pinterest, Facebook | All platform dimensions produced from one source; correct aspect ratios; file size optimized (< 5MB per image); WebP + PNG + JPEG variants; watermark overlay option | M |
| 6 | **n8n Workflow Orchestration** | Central workflow engine connecting all services: brief → images → mockups → video → resize → deliver. Visual workflow editor for customization. Webhook triggers for external integrations | n8n self-hosted in Docker; all workflows importable from JSON; webhook endpoints for Telegram bot; error handling with retry + notification; workflow execution < 5 min end-to-end | XL |
| 7 | **Content Library & Storage** | All generated content stored in S3-compatible storage (MinIO) with PostgreSQL metadata: prompt, brief, images, variants, templates used, publish status, platform links | Content searchable by date, prompt, platform, status; thumbnail previews; download originals; storage auto-cleanup after 90 days (configurable); API for CRUD | L |
| 8 | **Brand Kit System** | Per-user (or per-client) brand configuration: logo, colors (primary, secondary, accent), fonts, watermark, social handles, default hashtags, tone of voice description | Brand kit CRUD via bot commands and web UI; applied automatically to all generated content; multiple brand kits per user (agency use case); brand kit preview | M |

### P1 — Should-Have (Important but not blocking)

| # | Feature | Description | Acceptance Criteria | Complexity |
|---|---------|-------------|--------------------|--------------------|
| 1 | **AI Video Generation (Playwright + API dual-access)** | Auto-generate short-form video (15-60s) from content brief using triple pipeline: (A) **Creatomate API** for template-based branded content (text animations, product showcases, slideshows); (B) **Higgsfield via Playwright** — browser automation navigates to higgsfield.ai, uses Soul 2.0 for scene images, DoP for image→video, Speak v2 for lip-sync, Kling for text→video, Cinema Studio for multi-scene, Click to Ad for product URLs, all controlled via Playwright browser sessions with persistent login; (C) **Higgsfield API** as programmatic fallback for batch/high-throughput jobs. FFmpeg merges clips, adds overlays, compresses for platform specs | Video rendered in < 3 min; 1080x1920 (vertical) and 1920x1080 (horizontal) variants; text animations; background music; Higgsfield avatar lip-sync for talking-head content; Playwright accesses all 53 Higgsfield tools via web UI; Creatomate for branded template content | XL |
| 2 | **ChatGPT Conversational Content Workshop (via Playwright)** | Interactive mode: Playwright maintains a persistent ChatGPT browser session. User chats with the Telegram bot → bot relays to ChatGPT web UI via Playwright → ChatGPT refines content iteratively. "Make it more edgy", "Add a CTA", "Change the color palette to ocean tones", "Generate 5 more like this but for LinkedIn". Playwright captures ChatGPT's full responses including generated images, code blocks, and formatted text | Conversation context maintained in ChatGPT's native session (unlimited context); edits applied to existing content (not regenerated from scratch); Playwright downloads generated images directly from ChatGPT chat; supports image re-generation with modified prompts; supports caption rewrites; session persists across multiple user interactions | L |
| 3 | **Auto-Publish to Platforms** | One-tap publish: after approval, content is automatically posted to selected platforms via their APIs (Instagram, TikTok, YouTube, X/Twitter, LinkedIn, Facebook, Pinterest) | OAuth connection per platform; publish within 60s of approval; correct media format per platform; caption + hashtags applied per platform; publish confirmation with post URL | XL |
| 4 | **Carousel / Multi-Image Generator** | Generate carousel/slide posts (up to 10 images): AI creates a narrative arc across slides, each slide has unique visual + text, consistent brand style throughout | Up to 10 slides per carousel; consistent visual style; text readable at mobile size; swipe-worthy hooks on slide 1; CTA on last slide; export as individual PNGs + carousel bundle | L |
| 5 | **Batch Content Generation** | "Generate a week of content" / "Create 30 posts for March": AI plans an editorial calendar, generates diverse content across themes, avoids repetition, spaces posting optimally | Batch of 7-30 posts generated; diverse themes and formats; editorial calendar output; estimated generation time shown; progress updates via Telegram | M |
| 6 | **Content Scheduling Queue** | Schedule approved content for future posting: calendar view, drag-and-drop rescheduling, optimal time suggestions, queue management | Calendar view in web dashboard; Telegram commands for scheduling; queue status check; reschedule/cancel; timezone-aware | M |
| 7 | **Background Removal & Compositing** | Automatic background removal (rembg) for product photos, profile shots; composite onto solid colors, gradients, or AI-generated backgrounds | Background removed in < 5s; clean edge detection; composite onto preset backgrounds; supports batch processing | S |

### P2 — Nice-to-Have (If time permits)

| # | Feature | Description |
|---|---------|-------------|
| 1 | **Web Dashboard** | Next.js web app: content library browser, brand kit editor, analytics dashboard, template manager, team management |
| 2 | **Performance Analytics** | Track published content performance: engagement rate, reach, follower growth; AI suggests what's working and what to change |
| 3 | **A/B Testing** | Generate 2-3 variants of same content with different hooks/visuals/CTAs; publish and track which performs best; AI learns from results |
| 4 | **Voice-to-Content** | Send a voice note to the bot; it transcribes, understands intent, generates content brief, produces assets — fully hands-free |
| 5 | **Influencer Collab Templates** | Pre-built templates for brand deals: product placement mockups, sponsored post disclaimers, before/after templates, unboxing sequences |
| 6 | **Content Recycling Engine** | AI identifies top-performing past content and generates fresh variations: new angle, updated visuals, seasonal adaptation |
| 7 | **Competitor Analysis** | Monitor competitor accounts; AI analyzes their content strategy (posting frequency, themes, engagement patterns); suggests counter-strategies |
| 8 | **Custom AI Model Fine-Tuning** | Train a LoRA/fine-tuned image model on the influencer's face/style for consistent self-portraits and brand aesthetic |

---

## 4. Technical Constraints

**Required Tech Stack**:
- **Language**: TypeScript 5.x (all services) / Python 3.12+ (rembg worker, ML utilities)
- **Backend Framework**: NestJS (API server) + Telegraf (Telegram bot)
- **Frontend Framework**: Next.js 14 (web dashboard — P2)
- **Database**: PostgreSQL 16 (primary data) + Redis 7 (job queue via BullMQ, cache, rate limiting)
- **Object Storage**: MinIO (self-hosted S3-compatible) — or AWS S3 if cloud-deployed
- **Message Queue**: BullMQ (Redis-backed) — for async job processing (image gen, video render, publish)

**Hosting/Infrastructure**:
- **Primary**: Docker Compose (local dev + single-server production)
- **Cloud Provider**: Team's choice (AWS / DigitalOcean / Hetzner) — must support Docker
- **Domain**: TBD
- **CDN**: Cloudflare (free tier) for asset delivery

**Integrations**:

| Service | Purpose | Auth Method | Rate Limits | Monthly Cost |
|---------|---------|-------------|-------------|-------------|
| OpenAI API (gpt-4o-mini) | Captions, hashtags, briefs (volume) — text-only, always via API | API Key | Tier-based | ~$5-15 |
| OpenAI API (gpt-4o) | Complex briefs, content strategy — text-only, always via API | API Key | Tier-based | ~$5-10 |
| **ChatGPT Web (via Playwright)** | **PRIMARY image generation method** — Playwright logs into ChatGPT web UI, sends prompts, downloads generated images. Leverages ChatGPT Plus subscription ($20/mo flat) instead of per-image API costs. Also used for interactive content refinement | **Playwright browser session** (cookie persistence) | ChatGPT Plus rate limits | ~$20/mo (Plus sub) |
| OpenAI API (gpt-image-1) | **FALLBACK** image generation — used for batch jobs or when Playwright session is unavailable | API Key | Tier-based | ~$10-30 (reduced, fallback only) |
| Stability AI API | Image generation (variety/secondary fallback) | API Key | Credits-based | ~$10-20 |
| Creatomate API | Video rendering from templates (always via API — no web UI needed) | API Key | Plan-based | $41-89/mo |
| **Higgsfield Web (via Playwright)** | **PRIMARY access to all 53 Higgsfield tools** — Playwright logs into higgsfield.ai, navigates to each tool (Soul 2.0, DoP, Speak v2, Kling, Cinema Studio, Click to Ad, UGC Factory, Recast, Photodump, etc.), submits generation jobs, polls for completion, downloads results. Full catalog in `docs/HIGGSFIELD_TOOLS_REFERENCE.md` | **Playwright browser session** (cookie persistence) | Plan-based | Higgsfield subscription |
| Higgsfield Cloud API | **FALLBACK** for batch/high-throughput — used when Playwright is busy or for parallel job processing | hf-api-key + hf-secret headers | Plan-based | Usage-based |
| Photopea (Docker self-hosted) | PSD mockup automation | N/A (local) | N/A | $0 |
| rembg (Docker self-hosted) | Background removal | N/A (local) | N/A | $0 |
| Meta Graph API v21.0 | Instagram + Facebook publishing | OAuth 2.0 | 200/user/hour | $0 |
| TikTok Content Posting API | TikTok publishing | OAuth 2.0 | Gated access | $0 |
| YouTube Data API v3 | YouTube Shorts upload | OAuth 2.0 | 10K units/day | $0 |
| Telegram Bot API | Primary user interface | Bot Token | 30 msg/sec | $0 |
| FFmpeg (Docker) | Video post-processing | N/A (local) | N/A | $0 |
| Playwright | Browser automation for Photopea + web scraping + platform interactions | N/A (local) | N/A | $0 |

**Existing Codebase**: Greenfield — nothing exists yet.

**Package Manager**: pnpm (Node.js workspaces) / poetry (Python workers)

**Monorepo or Polyrepo**: Monorepo with pnpm workspaces:
```
content-factory/
├── packages/
│   ├── api/                    # NestJS API server
│   │   ├── src/
│   │   │   ├── modules/
│   │   │   │   ├── content/    # Content CRUD, library, search
│   │   │   │   ├── brand-kit/  # Brand kit management
│   │   │   │   ├── template/   # PSD + video template management
│   │   │   │   ├── generation/ # Image/video generation orchestration
│   │   │   │   ├── publishing/ # Platform publishing (Meta, TikTok, YT)
│   │   │   │   ├── scheduling/ # Content queue + calendar
│   │   │   │   ├── user/       # Auth, profiles, OAuth connections
│   │   │   │   └── analytics/  # Content performance tracking
│   │   │   └── common/         # Guards, interceptors, pipes
│   │   └── package.json
│   │
│   ├── bot/                    # Telegram Bot (Telegraf)
│   │   ├── src/
│   │   │   ├── commands/       # /start, /create, /brand, /batch, /schedule, /publish
│   │   │   ├── scenes/         # Conversation flows (create, edit, approve)
│   │   │   ├── handlers/       # Message handlers (text, voice, photo)
│   │   │   ├── keyboards/      # Inline keyboards (approve/edit/regenerate/publish)
│   │   │   └── services/       # API client, media upload, callback handlers
│   │   └── package.json
│   │
│   ├── photopea-worker/        # Playwright + Photopea Automation
│   │   ├── src/
│   │   │   ├── browser/        # Playwright browser management
│   │   │   │   ├── pool.ts     # Browser context pool (reuse across jobs)
│   │   │   │   ├── page.ts     # Page lifecycle (navigate to Photopea, wait "done")
│   │   │   │   └── health.ts   # Verify Photopea loaded and responsive
│   │   │   ├── templates/      # Template loader, smart object replacer
│   │   │   ├── scripts/        # Photopea JS scripts (postMessage payloads)
│   │   │   ├── exporter/       # Multi-format export (PNG, JPG, WebP, PSD)
│   │   │   └── queue/          # BullMQ job consumer for mockup requests
│   │   └── package.json
│   │
│   ├── browser-automator/      # Playwright Web Automation — PRIMARY access layer for ChatGPT + Higgsfield
│   │   ├── src/
│   │   │   ├── core/           # Playwright browser/context pool, session persistence, cookie management
│   │   │   │   ├── pool.ts     # Browser context pool (reuse logged-in sessions)
│   │   │   │   ├── session.ts  # Cookie/localStorage persistence (stay logged in across restarts)
│   │   │   │   ├── stealth.ts  # Anti-detection (user-agent rotation, fingerprint masking)
│   │   │   │   └── retry.ts    # Retry logic (page reload, re-login on session expiry)
│   │   │   ├── chatgpt/        # ChatGPT Web Automation (PRIMARY image generation)
│   │   │   │   ├── auth.ts     # Login to ChatGPT (email/password or session cookie restore)
│   │   │   │   ├── chat.ts     # Send prompts, wait for response, parse output
│   │   │   │   ├── image.ts    # Trigger image generation, wait for render, download result
│   │   │   │   ├── refine.ts   # Iterative refinement ("make it more X", "change Y")
│   │   │   │   └── download.ts # Extract and download generated images from chat DOM
│   │   │   ├── higgsfield/     # Higgsfield Web Automation (PRIMARY access to 53 tools)
│   │   │   │   ├── auth.ts     # Login to higgsfield.ai (session cookie persistence)
│   │   │   │   ├── soul.ts     # Navigate to Soul 2.0, submit prompt, download image
│   │   │   │   ├── soul-id.ts  # Create/manage persistent character avatars
│   │   │   │   ├── dop.ts      # Upload image → DoP, select camera preset, download video
│   │   │   │   ├── speak.ts    # Navigate to Speak v2/Lipsync Studio, submit text, download video
│   │   │   │   ├── kling.ts    # Kling 2.6/3.0 text→video via web UI
│   │   │   │   ├── cinema.ts   # Cinema Studio multi-scene video production
│   │   │   │   ├── click-to-ad.ts  # Paste product URL → auto-generate UGC ad
│   │   │   │   ├── ugc.ts      # UGC Factory batch content generation
│   │   │   │   ├── photodump.ts    # Same character → multiple scenes
│   │   │   │   ├── recast.ts   # Face swap in existing videos
│   │   │   │   ├── effects.ts  # Style transfer, outfit swap, relight, visual effects
│   │   │   │   └── download.ts # Poll for completion, extract download URLs from DOM
│   │   │   ├── photopea/       # Photopea web fallback (if Docker unavailable)
│   │   │   ├── platforms/      # Platform-specific automation (login, post, scrape analytics)
│   │   │   └── scrapers/       # Trending hashtags, competitor content, reference images
│   │   └── package.json
│   │
│   ├── video-worker/           # Video Generation Pipeline
│   │   ├── src/
│   │   │   ├── creatomate/     # Creatomate API client + template renderer
│   │   │   ├── higgsfield/     # Higgsfield AI client (Soul, DoP, Speak v2)
│   │   │   │   ├── soul.ts     # Text2Image scene generation
│   │   │   │   ├── dop.ts      # Image2Video motion generation
│   │   │   │   ├── speak.ts    # Lip-sync talking-head video
│   │   │   │   └── client.ts   # Base HTTP client (hf-api-key + hf-secret auth)
│   │   │   ├── ffmpeg/         # FFmpeg post-processing (merge, overlay, compress)
│   │   │   ├── templates/      # Video template definitions (JSON)
│   │   │   └── queue/          # BullMQ job consumer for video requests
│   │   └── package.json
│   │
│   ├── image-processor/        # Image Processing Pipeline
│   │   ├── src/
│   │   │   ├── resize/         # Platform-specific resizing (sharp)
│   │   │   ├── background/     # rembg integration (HTTP call to Python service)
│   │   │   ├── watermark/      # Logo/handle overlay
│   │   │   ├── optimize/       # Compression, format conversion
│   │   │   └── queue/          # BullMQ job consumer
│   │   └── package.json
│   │
│   ├── web/                    # Next.js Dashboard (P2)
│   │   ├── src/app/
│   │   │   ├── dashboard/      # Content library, calendar, analytics
│   │   │   ├── brand-kits/     # Brand kit editor
│   │   │   ├── templates/      # Template browser
│   │   │   └── settings/       # Account, connections, team
│   │   └── package.json
│   │
│   └── shared/                 # Shared Code
│       ├── src/
│       │   ├── types/          # TypeScript interfaces (Content, BrandKit, Template, etc.)
│       │   ├── constants/      # Platform dimensions, limits, formats
│       │   ├── utils/          # Date formatting, slug generation, validation
│       │   └── platform-sdk/   # Unified platform API client (Meta, TikTok, YT)
│       └── package.json
│
├── workers/
│   └── rembg/                  # Python rembg HTTP server (Dockerfile)
│       ├── server.py           # FastAPI wrapper around rembg
│       ├── requirements.txt
│       └── Dockerfile
│
├── n8n-workflows/              # Exported n8n Workflows
│   ├── 01-content-generation-pipeline.json
│   ├── 02-image-generation.json
│   ├── 03-mockup-generation.json
│   ├── 04-video-generation.json
│   ├── 05-multi-platform-resize.json
│   ├── 06-auto-publish.json
│   ├── 07-batch-content.json
│   ├── 08-analytics-collection.json
│   └── README.md
│
├── templates/
│   ├── psd/                    # Photopea PSD templates
│   │   ├── instagram-feed/     # 1080x1080 templates
│   │   ├── instagram-story/    # 1080x1920 templates
│   │   ├── tiktok-cover/       # 1080x1920 templates
│   │   ├── youtube-thumb/      # 1280x720 templates
│   │   ├── carousel/           # Multi-slide templates
│   │   └── README.md           # Template creation guide
│   └── video/                  # Creatomate video template JSONs
│       ├── short-form-reel/
│       ├── product-showcase/
│       ├── quote-card-animated/
│       └── README.md
│
├── docker-compose.yml          # Full stack: n8n, photopea, rembg, postgres, redis, minio
├── docker-compose.dev.yml      # Dev overrides (hot reload, debug ports)
├── .env.example                # All required env vars (NO real keys)
├── pnpm-workspace.yaml
├── turbo.json
├── tsconfig.base.json
└── .gitignore
```

---

## 5. Non-Functional Requirements

**Performance**:
- API response time: P95 < 500ms (CRUD operations)
- Content generation end-to-end: < 5 minutes (prompt → all assets ready)
- Image generation: < 30s per image (AI generation + processing)
- Mockup generation: < 10s per template (Photopea smart object replacement + export)
- Video rendering: < 2 minutes per 30s video (Creatomate API)
- Multi-platform resize: < 5s for all platform variants from one source
- Concurrent users: 50 simultaneous (initial launch)

**Security**:
- Authentication: Telegram user ID (bot) + JWT (web dashboard + API)
- Authorization: User-scoped data isolation (each user sees only their content)
- Data sensitivity: OAuth tokens (encrypted AES-256 at rest), API keys (environment variables only, never in DB)
- Compliance: GDPR (user data deletion on request), platform TOS compliance
- Encryption: TLS 1.3 in transit, AES-256 at rest for OAuth tokens and API credentials

**Scalability**:
- Expected launch users: 50
- Expected 6-month users: 500
- Expected 1-year users: 2,000
- Scaling strategy: Horizontal — add worker containers (Photopea, video, image) independently; BullMQ auto-distributes jobs

**Availability**:
- Uptime target: 99.5% (scheduling service: 99.9% — missed scheduled posts = lost engagement)
- Recovery time objective (RTO): < 1 hour
- Recovery point objective (RPO): < 15 minutes
- Multi-region: No (single region for v1.0)

**Accessibility**:
- WCAG level: AA (web dashboard only — P2)
- Telegram bot: Inherits Telegram's accessibility
- Internationalization: English only for v1.0

**Observability**:
- Logging: Structured JSON (Pino for Node.js services) — per-job logging with correlation IDs
- Metrics: Prometheus + Grafana (generation success rate, queue depth, API latency, cost tracking)
- Tracing: OpenTelemetry (trace content from prompt → delivery across all services)
- Alerting: Telegram alerts to admin (generation failures, API rate limits, queue backlog > 100, budget threshold hit)

---

## 6. Testing Requirements

**Test Coverage Target**: >= 75% line coverage (platform SDK: >= 90%)

**Required Test Types**:
- [x] Unit tests (mandatory — business logic, formatters, prompt builders, dimension calculators)
- [x] Integration tests (mandatory — API endpoints, BullMQ job processing, database queries)
- [x] E2E tests (mandatory — Telegram bot conversation flows, content generation pipeline)
- [x] Performance/load tests (generation pipeline throughput under concurrent requests)
- [x] Security scanning (SAST + dependency audit + secrets detection)
- [ ] Visual regression tests (P2 — web dashboard only)
- [x] Contract tests (Platform API response schema validation — critical for Meta, TikTok, YouTube)

**CI/CD Requirements**:
- [x] GitHub Actions (tested locally with `act` before push)
- [x] Pre-commit hooks (lint, format, type-check, secrets scan)
- [x] Branch protection (require PR reviews, passing CI)
- [x] Automated deployment to staging on merge to develop
- [x] Manual approval gate for production deployment

**Testing Tools**:
- Jest + Supertest (NestJS unit + integration)
- Playwright (E2E for web dashboard — P2)
- Telegraf test utilities (bot conversation testing)
- k6 (load testing — generation pipeline throughput)
- Gitleaks (secrets detection)
- Trivy (container scanning)

---

## 7. Timeline & Milestones

**Hard Deadline**: Flexible — quality over speed.

**Milestones**:

| # | Milestone | Deliverables | Success Criteria |
|---|-----------|-------------|-----------------|
| M1 | **Infrastructure & Foundation** | Docker Compose stack (n8n, Photopea, rembg, PostgreSQL, Redis, MinIO), NestJS API skeleton, Telegram bot skeleton, shared types, CI/CD pipeline | All services start with `docker compose up`; health checks pass; CI runs locally with `act`; bot responds to /start |
| M2 | **AI Content Brain + Playwright Access Layer** | GPT-4o API for text briefs/captions/hashtags; **Playwright → ChatGPT web** as primary image generation (persistent session, cookie management, DOM parsing, image download); **Playwright → Higgsfield web** as primary AI image/video generation (Soul 2.0, Soul ID); OpenAI API (gpt-image-1) + Stability AI as API fallbacks; prompt engineering system with style presets; brand kit system; session persistence for ChatGPT + Higgsfield logins | Text prompt → full brief in < 15s; 3 image variants via Playwright → ChatGPT in < 90s; Playwright sessions persist across restarts (no re-login per job); fallback to API works automatically when Playwright fails; brand kit applied to prompts; style presets (10+ presets) produce visually distinct results |
| M3 | **Photopea Mockup Engine** | Playwright + Photopea Docker automation; PSD template system (smart object replacement); text overlay engine; multi-format export pipeline | PSD template loaded + smart object replaced + exported in < 10s; 10+ starter templates (IG feed, story, carousel, YT thumb); brand kit (logo, colors, handle) applied automatically |
| M4 | **Image Processing Pipeline** | sharp multi-platform resizer; rembg background removal integration; watermark engine; format optimizer; n8n workflow connecting all image services | One source image → all platform dimensions in < 5s; background removal in < 5s; watermark correctly positioned; WebP + PNG + JPEG variants; file size < 5MB |
| M5 | **Video Production** | Dual video pipeline: (A) Creatomate API for template-based branded content + (B) Higgsfield AI integration (Soul 2.0 image gen, Soul ID character consistency, DoP image→video, Speak v2 lip-sync, Kling 3.0 text→video, Cinema Studio multi-scene, Click to Ad, UGC Factory); FFmpeg post-processing; n8n video workflow. See `docs/HIGGSFIELD_TOOLS_REFERENCE.md` for all 53 Higgsfield tools | Template video rendered < 2 min (Creatomate); AI avatar lip-sync video < 3 min (Higgsfield Speak v2); cinematic reel < 3 min (Kling 3.0 + DoP); character consistent across all generations (Soul ID); 5+ Creatomate templates + 5+ Higgsfield pipelines |
| M6 | **Telegram Bot — Full UX** | Complete conversation flows: create, edit, regenerate, approve, batch, schedule, brand kit management; inline keyboards; media delivery; voice-to-content | Full create → approve flow works end-to-end via Telegram; content delivered as media messages; approve/edit/regenerate buttons functional; batch generation of 7 posts |
| M7 | **Auto-Publishing** | Meta Graph API (IG + FB), TikTok Content Posting API, YouTube Data API v3 integration; OAuth connection flow; one-tap publish | OAuth works for all 3 platforms; approved content published within 60s; correct format per platform; publish confirmation with post URL sent to bot |
| M8 | **Production Launch** | Full deployment, monitoring, alerting, runbooks, performance optimization, final QA | All services running stable for 48h; < 1% error rate; monitoring dashboards live; alerting functional; runbooks complete |

**Budget Constraints**:
- Infrastructure: $20-50/month (VPS: Hetzner CX32 or DigitalOcean Droplet + storage)
- AI APIs: $50-100/month (OpenAI + Stability AI, based on ~500 generations/month)
- Video API: $41-89/month (Creatomate)
- Total estimated: $110-240/month operational

---

## 7.1 Cost Approval & Payment Governance

> **MANDATORY** — Team Leader produces `COST_ESTIMATION.md` BEFORE any work begins.

**Token Budget Tolerance**: < $30 per full team run. Inform me of projected cost before starting.

**Payment Authorization Rules**:
- **Auto-approve threshold**: $0 — always ask before any payment
- **Requires explicit approval**: All API tier subscriptions, cloud hosting provisioning, domain purchases, Creatomate plan signup
- **Forbidden without user present**: Any recurring subscription, any production cloud resource provisioning, any ad spend

**External Service Payments**:

| Service | Expected Cost | Payment Method | Pre-Approved? |
|---------|--------------|----------------|---------------|
| Hetzner VPS (CX32) | ~$16/mo | Card | No — ask first |
| OpenAI API credits | ~$50-100/mo | Card / credits | No — ask first |
| Stability AI credits | ~$10-20/mo | Card / credits | No — ask first |
| Creatomate API plan | $41-89/mo | Card | No — ask first |
| Domain registration | ~$12/year | Card | No — ask first |
| Cloudflare (free tier) | $0 | N/A | Yes |

**Cost Estimation Detail Level**: Detailed per-wave breakdown

**What happens if actual costs exceed estimate?**: Stop and ask

---

## 8. Success Criteria

**Launch Criteria** (ALL must be true before v1.0):
- [ ] Telegram bot handles full create → approve → publish flow
- [ ] AI generates content brief from simple text prompt in < 15s
- [ ] 3 image variants generated per request in < 90s total
- [ ] Photopea mockup engine processes PSD templates with smart object replacement in < 10s
- [ ] Multi-platform resize produces all variants in < 5s
- [ ] Video rendering works for at least 3 template types in < 2 min
- [ ] Auto-publish works for at least Instagram (Meta Graph API)
- [ ] Brand kit system applies consistently across all generated content
- [ ] Content library stores and retrieves all generated assets
- [ ] Unit test coverage >= 75%
- [ ] Zero CRITICAL/HIGH security vulnerabilities
- [ ] All API credentials encrypted at rest, never in source code
- [ ] Docker Compose stack starts all services with one command
- [ ] Monitoring dashboards live (Grafana)
- [ ] Generation error rate < 2%

**KPIs**:

| Metric | Target | How to Measure |
|--------|--------|----------------|
| Prompt-to-Content Time | < 5 min end-to-end | Timestamp from Telegram message to content delivery |
| Image Generation Success Rate | >= 98% | Successful generations / total requests |
| Mockup Processing Time | < 10s per template | Photopea worker job duration |
| Video Render Success Rate | >= 95% | Successful Creatomate renders / total requests |
| Publishing Success Rate | >= 99% | Successfully published / total publish attempts |
| User Satisfaction (approve rate) | >= 70% first-try approval | Approved without regeneration / total generated |
| Monthly Cost per User | < $5 at 500 users | Total API costs / active users |

**Definition of Done**: All P0 features deployed, Telegram bot handles end-to-end content creation, at least 10 PSD templates + 5 video templates included, Instagram auto-publish working, monitoring active for 48h with < 2% error rate, Docker Compose one-command deployment documented.

---

## 9. Reference & Inspiration

**Competitor/Reference Products**:

| Product | What to Learn | What to Avoid |
|---------|--------------|---------------|
| Canva Magic Studio | AI-powered design from text, brand kit system, template variety | Bloated feature set, slow for mobile-first users, expensive Pro tier |
| Predis.ai | Social media AI content generation, caption + hashtag AI, multi-platform | Generic AI output, lacks design customization, limited template control |
| Ocoya | AI copywriting + scheduling + analytics in one tool | Weak image generation, template limitations, poor video support |
| Lately.ai | AI content repurposing, learns from past performance | Text-only focus, no image/video generation, enterprise pricing |
| Pictory.ai | Text-to-video for social media, auto-captions | Limited to stock footage, no custom brand templates, slow rendering |
| Creatopy | Banner/ad automation, template-based, multi-format export | Ad-focused (not organic social), complex UI, no AI generation |

**Design Inspiration**: Telegram bots with rich media output (MidJourney Discord bot UX adapted for Telegram)

**Technical References**:
- Photopea API: https://www.photopea.com/api/ (postMessage API, scripting docs)
- Photopea Smart Objects scripting: https://www.photopea.com/tuts/edit-smart-objects-with-a-script/
- HeadlessPhotopea npm: https://github.com/yikuansun/HeadlessPhotopea
- Photopea Docker: https://hub.docker.com/r/shtse8/photopea
- Creatomate API: https://creatomate.com/docs/api/reference/introduction
- Creatomate + n8n: https://creatomate.com/blog/how-to-automate-video-creation-with-n8n
- OpenAI gpt-image-1: https://platform.openai.com/docs/models/gpt-image-1
- Stability AI API: https://platform.stability.ai/docs/api-reference
- Meta Graph API (IG publishing): https://developers.facebook.com/docs/instagram-platform/instagram-graph-api/content-publishing
- TikTok Content Posting: https://developers.tiktok.com/products/content-posting-api/
- YouTube Upload: https://developers.google.com/youtube/v3/docs/videos/insert
- Telegraf (Telegram bot framework): https://telegraf.js.org/
- sharp (image processing): https://sharp.pixelplumbing.com/
- rembg (background removal): https://github.com/danielgatis/rembg
- BullMQ (job queue): https://docs.bullmq.io/
- Remotion (React video — future consideration): https://www.remotion.dev/

---

## 10. Out of Scope

**Explicitly NOT building** (agents must refuse if asked):
1. Native mobile app (iOS/Android) — Telegram bot + responsive web is the interface
2. Real-time video editing (cuts, transitions in-browser) — pre-rendered templates only
3. Social media account management (follower management, DM automation, engagement pods)
4. Influencer marketplace or brand deal matching
5. Payment processing or monetization features (no Stripe, no subscriptions for end users in v1.0)
6. Live streaming or real-time broadcast
7. Full CRM or agency management suite

**Deferred to future versions**:
1. Web dashboard (P2 — Next.js)
2. Performance analytics + AI recommendations
3. A/B testing with automatic winner selection
4. Custom AI model fine-tuning (LoRA on influencer's style)
5. White-label / multi-tenant SaaS mode
6. Additional platforms (Pinterest, LinkedIn, X/Twitter publishing)
7. Content recycling engine
8. Competitor analysis

---

## 11. Risk & Constraints

**Known Risks**:

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| Photopea Docker self-hosting is unofficial (community image) | M | H | Test extensively; fallback to Playwright + photopea.com if Docker image breaks; abstract behind interface |
| OpenAI API rate limits or outages block generation | M | H | Stability AI as image fallback; BullMQ retry with exponential backoff; queue buffers bursts |
| Creatomate pricing increases or API changes | L | M | Abstract video renderer behind interface; FFmpeg + Remotion as self-hosted fallback |
| TikTok Content Posting API access denied (gated) | H | M | Launch without TikTok auto-publish; manual download + upload flow; reapply quarterly |
| Meta Graph API App Review rejection | M | H | Follow guidelines strictly; submit with full test video; have manual publish fallback |
| Photopea smart object replacement is fragile (multi-step postMessage) | M | M | Build robust retry logic; sequential step verification; health check between steps; template validation suite |
| AI-generated images don't match influencer's brand aesthetic | M | M | Style presets with detailed prompts; brand kit color injection into prompts; iterative refinement via chatbot; allow image upload as style reference |
| Docker Compose stack too resource-heavy for small VPS | M | L | Profile memory usage; Photopea workers scale independently; start with 2 Photopea instances, scale as needed |
| gpt-image-1 pricing changes (OpenAI model deprecation pattern) | L | M | Abstract behind generation interface; support multiple providers; monitor deprecation notices |
| ChatGPT web UI DOM changes break Playwright selectors | H | M | Use resilient selectors (data-testid, aria-labels, text content); implement selector versioning; automated DOM change detection alerts; API fallback activates instantly |
| ChatGPT detects Playwright automation (captcha, bot detection) | M | M | Playwright stealth mode (fingerprint masking, human-like delays, mouse movements); persistent sessions reduce login frequency; rotate user agents; API fallback |
| Higgsfield web UI changes break Playwright automation | M | M | Same resilient selector strategy as ChatGPT; automated visual regression tests on Higgsfield pages; API fallback; weekly automated UI smoke tests |
| ChatGPT Plus session rate limits (too many image gens) | M | L | Queue and throttle Playwright requests; space generations 30s apart; overflow to API when rate limited |
| Playwright Docker container uses too much RAM (Chromium instances) | M | M | Context pooling (max 5 concurrent); aggressive context recycling; shared browser instance; memory monitoring alerts |

**Hard Constraints** (non-negotiable):
- All API credentials stored as environment variables, NEVER in source code or database (except encrypted OAuth tokens)
- .env file MUST be gitignored — .env.example with placeholders is committed
- Docker Compose must bring up the full stack with one command
- Telegram bot must work on mobile (no desktop-only features)
- All generated content must be watermark-removable (user can toggle watermark on/off)
- NEVER store user social media passwords — OAuth only
- Respect all platform API rate limits — never brute-force or circumvent

**Soft Constraints** (preferred but negotiable):
- Prefer TypeScript for all services (Python OK for rembg worker only)
- Prefer self-hosted over paid SaaS where possible (minimize recurring costs)
- Prefer Photopea over Canva API for design automation (free, PSD support)
- Prefer BullMQ over RabbitMQ/Kafka (simpler, Redis-backed, good enough for scale target)

---

## 11.1 Dynamic Agent Scaling

**Allow PM to spawn extra agents?**: Yes, with TL approval

**Max concurrent agents**: 15

**Scaling triggers**:
- Photopea worker (XL complexity) can be split: template management agent + Playwright automation agent
- Video worker can be split: Creatomate integration agent + FFmpeg post-processing agent
- If Telegram bot grows complex, split: command handler agent + conversation flow agent
- QA finds >= 5 blocking bugs requiring parallel fix agents

**Agent types the PM may add**:
- [x] Additional Backend Engineers (per-module: content, publishing, scheduling)
- [x] Additional Integration Engineers (per-platform: Meta, TikTok, YouTube)
- [x] Additional QA Engineers
- [x] Specialist agents (Photopea scripting expert, video template designer, prompt engineer)
- [x] Any role from the team roster

**Scaling constraints**:
- Extra agents MUST appear in `COST_ESTIMATION.md` revision (user re-approves if cost increases > 20%)
- Extra agents inherit same execution protocol, evidence requirements, and atomic commit rules
- PM documents scaling decisions in `.team/SCALING_LOG.md`

---

## 12. Evidence & Proof Requirements

**What proof do you need from the team?**
- [x] Screenshots of running application (Telegram bot conversations, generated content samples)
- [x] Test result reports (Jest coverage, Playwright results)
- [x] Build logs showing zero errors
- [x] CI/CD pipeline passing locally (act) and remotely
- [x] Security scan reports (zero CRITICAL/HIGH)
- [x] Performance benchmark results (generation pipeline timing, concurrent request handling)
- [x] Deployment verification (health check passing for all Docker services)
- [x] API documentation (OpenAPI/Swagger for NestJS API)
- [x] Database migration scripts tested
- [x] Dependency audit clean
- [x] Photopea automation evidence (PSD template → processed output comparison, timing logs)
- [x] Video rendering evidence (Creatomate template → rendered MP4 output, timing)
- [x] Platform API integration evidence (OAuth success, test publish to sandbox accounts)
- [x] Docker Compose full stack startup evidence (all services healthy)

**Reporting Frequency**: Every 6 hours (default)

**Final Deliverable**: Both PPTX + PDF

---

## 12.1 Data Preservation & Uncertainty Policy

**Data Preservation (No-Delete Rule)**:

All data produced during execution is permanent. Nothing is ever deleted.

- **Archive method for files**: Move to `.team/archive/{date}_{filename}` (default)
- **Archive method for table rows**: Add `status: archived` column (default)
- **Archive method for documents**: Add `[ARCHIVED {date}]` marker (default)
- **Git history protection**: Never rebase/squash published commits (non-negotiable)

**Uncertainty Escalation**:

- **Escalation threshold**: < 90% confidence → escalate
- **Escalation response time expectation**: Within hours (I'll check periodically)
- **What counts as "unsure"**: Any action that might delete data, cost money, affect external services (posting to real social accounts, API subscriptions), be irreversible, or fall outside this strategy
- **Preferred escalation format**: Short question with 2-3 options and a recommendation

---

## 13. GitHub Auto-Sync Policy

**Auto-sync frequency**: Every agent completion (default)

**Auto-push enabled?**: Yes

**Branch strategy for auto-sync**:
- Working branch: `ai-team` **(MANDATORY)**
- Merge to main: **ONLY after Team Leader receives explicit user approval**
- No agent may merge `ai-team` → `main` without user saying "approved"

**What gets auto-synced**:
- [x] `.team/` planning artifacts
- [x] `.team/evidence/` proof artifacts
- [x] Source code changes
- [x] `.team/COMMIT_LOG.md` updates
- [x] `.team/reports/` PPTX + PDF
- [x] `COST_ESTIMATION.md` and revisions

---

## 14. Additional Context

### Photopea Automation Architecture (Critical Path)

The Photopea mockup engine is the most technically complex component. Here's the required architecture:

**Self-hosted Photopea Docker**:
```bash
docker run --rm -p 8887:8887 shtse8/photopea
# or
docker run --rm -p 8887:8887 kovaszab/photopea
```

**Playwright Controller Pattern**:
```
photopea-worker/
├── src/
│   ├── browser/
│   │   ├── pool.ts            # Playwright browser pool (reuse instances)
│   │   ├── page-manager.ts    # Page lifecycle (create, navigate, destroy)
│   │   └── health-check.ts    # Verify Photopea loaded and ready
│   ├── templates/
│   │   ├── loader.ts          # Load PSD from MinIO → ArrayBuffer → postMessage
│   │   ├── smart-object.ts    # Multi-step smart object replacement
│   │   └── text-layer.ts      # Text content + style replacement
│   ├── scripts/               # Photopea JS scripts sent via postMessage
│   │   ├── replace-smart-object.js
│   │   ├── update-text-layer.js
│   │   ├── apply-brand-colors.js
│   │   └── export-all-formats.js
│   └── exporter/
│       ├── multi-format.ts    # Export PNG + JPG + WebP + PSD
│       └── platform-sizes.ts  # Resize to platform dimensions
```

**Key technical constraint**: Photopea scripts are synchronous. Smart object replacement requires sequential postMessage calls with "done" acknowledgment between each step. The worker MUST implement a step-by-step state machine:
1. Send PSD ArrayBuffer → wait for "done"
2. Send script: select smart object layer → wait for "done"
3. Send script: open smart object for editing → wait for "done"
4. Send replacement image ArrayBuffer → wait for "done"
5. Send script: flatten, save, close smart object → wait for "done"
6. Send script: export final result → receive ArrayBuffer

### PSD Template Standards

All PSD templates MUST follow this structure:
- Layer named `photo-placeholder` — smart object for main image
- Layer named `text-headline` — text layer for primary copy
- Layer named `text-caption` — text layer for secondary copy
- Layer named `brand-logo` — smart object for brand logo
- Layer named `brand-handle` — text layer for @handle
- Layer group `background` — background elements
- Document color profile: sRGB
- Working resolution: 2x target (e.g., 2160x2160 for 1080x1080 output)

### Platform Dimension Matrix

| Platform | Format | Width | Height | Aspect | Max File Size |
|----------|--------|-------|--------|--------|--------------|
| Instagram Feed | Square | 1080 | 1080 | 1:1 | 30MB |
| Instagram Feed | Portrait | 1080 | 1350 | 4:5 | 30MB |
| Instagram Story/Reel | Vertical | 1080 | 1920 | 9:16 | 30MB |
| Instagram Carousel | Square | 1080 | 1080 | 1:1 | 30MB |
| TikTok | Vertical | 1080 | 1920 | 9:16 | 287MB (video) |
| YouTube Thumbnail | Landscape | 1280 | 720 | 16:9 | 2MB |
| YouTube Short | Vertical | 1080 | 1920 | 9:16 | — |
| X/Twitter | Landscape | 1200 | 675 | 16:9 | 5MB |
| LinkedIn | Landscape | 1200 | 627 | 1.91:1 | 10MB |
| Facebook Feed | Square | 1080 | 1080 | 1:1 | 30MB |
| Pinterest | Vertical | 1000 | 1500 | 2:3 | 20MB |

### Environment Variables Required (.env.example)

```bash
# === DATABASE ===
DATABASE_URL=postgresql://contentfactory:password@localhost:5432/contentfactory
REDIS_URL=redis://localhost:6379

# === STORAGE ===
MINIO_ENDPOINT=localhost
MINIO_PORT=9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=content-factory

# === TELEGRAM ===
TELEGRAM_BOT_TOKEN=your-bot-token
TELEGRAM_ADMIN_CHAT_ID=your-chat-id

# === OPENAI ===
OPENAI_API_KEY=sk-your-key

# === STABILITY AI ===
STABILITY_API_KEY=sk-your-key

# === CREATOMATE ===
CREATOMATE_API_KEY=your-key

# === HIGGSFIELD AI ===
HIGGSFIELD_API_KEY=your-hf-api-key
HIGGSFIELD_SECRET=your-hf-secret
HIGGSFIELD_AVATAR_ID=your-avatar-id

# === PHOTOPEA ===
PHOTOPEA_URL=http://localhost:8887

# === REMBG ===
REMBG_URL=http://localhost:7000

# === PLATFORM OAUTH (filled after user connects accounts) ===
# META_APP_ID=
# META_APP_SECRET=
# TIKTOK_APP_ID=
# TIKTOK_APP_SECRET=
# YOUTUBE_CLIENT_ID=
# YOUTUBE_CLIENT_SECRET=
```

### Docker Compose Services

The `docker-compose.yml` must include these services:
1. `postgres` — PostgreSQL 16 with persistent volume
2. `redis` — Redis 7 with persistence
3. `minio` — MinIO S3-compatible storage
4. `n8n` — n8n workflow engine (custom image with FFmpeg: `n8n-ffmpeg`)
5. `photopea` — Self-hosted Photopea (`shtse8/photopea`)
6. `rembg` — Python rembg HTTP server (custom Dockerfile)
7. `api` — NestJS API server
8. `bot` — Telegram bot
9. `photopea-worker` — Playwright + Photopea job consumer (needs Playwright browsers installed)
10. `video-worker` — Creatomate + Higgsfield + FFmpeg job consumer
11. `image-processor` — sharp + rembg job consumer
12. `browser-automator` — Playwright-based web automation (ChatGPT web, platform scraping, fallback flows)
13. `grafana` — Monitoring dashboard
14. `prometheus` — Metrics collection

### Higgsfield AI Integration Architecture

Higgsfield provides three core APIs for AI avatar video generation (base URL: `https://platform.higgsfield.ai`):

| API | Purpose | Endpoint Pattern | Output |
|-----|---------|-----------------|--------|
| **Soul** | Text-to-Image scene generation | `POST /api/soul/generate` | High-quality scene images from text prompts |
| **DoP** (Director of Photography) | Image-to-Video motion | `POST /api/dop/generate` | Animated video from static image (camera movements, parallax) |
| **Speak v2** | Lip-sync talking-head | `POST /api/speak/v2/generate` | Avatar speaks with synced lip movements from text/audio |

**Auth**: Both `hf-api-key` and `hf-secret` headers required on every request.

**Pipeline for talking-head influencer content**:
```
Text Script (GPT-4o) → Speak v2 (lip-sync avatar video)
                     → Soul (background scene generation)
                     → DoP (scene motion/parallax)
                     → FFmpeg (merge avatar + scene + music + text overlay)
                     → Final MP4
```

**Pipeline for cinematic short-form content**:
```
Content Brief (GPT-4o) → Soul (9 scene images from script)
                       → DoP (each scene → video clip with motion)
                       → FFmpeg (concatenate all clips + transitions + audio)
                       → Final MP4
```

This dual pipeline means the video-worker handles two distinct flows:
- **Template-based** (Creatomate): branded content, product showcases, text animations
- **AI-generated** (Higgsfield): talking-head content, cinematic scenes, dynamic visuals

### Playwright Web Automation Architecture (CRITICAL — Primary Access Layer)

> **ARCHITECTURAL DECISION**: Playwright is the **PRIMARY** method for accessing ChatGPT and Higgsfield.
> API access is the **FALLBACK** for batch jobs or when Playwright sessions are unavailable.
> This saves significant cost (ChatGPT Plus $20/mo flat vs. $0.02-0.19/image via API) and
> unlocks the **full 53-tool Higgsfield web UI** which has more features than the Cloud API.

Playwright serves as the unified browser automation layer across the entire platform:

| Use Case | What Playwright Does | Why | Priority |
|----------|---------------------|-----|----------|
| **ChatGPT Image Generation** | Logs into ChatGPT web, sends image generation prompts in the chat UI, waits for image render, extracts and downloads generated images from the DOM | **PRIMARY image generation** — $20/mo flat (ChatGPT Plus) vs $0.02-0.19/image (API). At 500 images/month, saves $10-95/mo. Also accesses GPT-4o vision features in the chat that aren't in the image-only API | **P0** |
| **ChatGPT Content Refinement** | Maintains persistent ChatGPT conversation sessions. User says "make it more edgy" → bot relays to ChatGPT via Playwright → ChatGPT refines → bot sends refined content back | Interactive refinement uses ChatGPT's native conversation memory — far better context than stateless API calls | **P0** |
| **Higgsfield Soul 2.0 / Soul ID** | Navigates to higgsfield.ai/create, selects Soul 2.0, enters prompt, configures style/aspect ratio, submits, polls for completion, downloads generated image | **PRIMARY image generation for character-consistent content** — Soul ID maintains avatar identity across generations | **P0** |
| **Higgsfield DoP (Image→Video)** | Uploads a generated image to DoP tool, selects camera preset (from 70+), sets duration, submits, downloads generated video | Turns every AI image into a cinematic video clip — the core of the video pipeline | **P0** |
| **Higgsfield Speak v2 / Lipsync Studio** | Navigates to Lipsync Studio, uploads avatar photo, enters script text, selects language/emotion, submits, downloads lip-synced talking-head video | Talking-head content without the influencer recording anything — massive productivity gain | **P0** |
| **Higgsfield Kling 3.0** | Navigates to Kling video generation, enters text prompt, configures duration/aspect, submits, downloads video | Full text-to-video generation for reels, TikToks, shorts | **P0** |
| **Higgsfield Cinema Studio** | Uses Cinema Studio for multi-scene video production — configure intro, body, CTA scenes, transitions | Multi-scene videos from one brief — no manual editing | **P1** |
| **Higgsfield Click to Ad** | Pastes product URL into Click to Ad tool, downloads generated UGC ad video | Instant ad creation from product links — monetization content | **P1** |
| **Higgsfield UGC Factory** | Submits brief to UGC Factory, downloads batch of authentic-looking promotional videos | Batch UGC content at scale | **P1** |
| **Higgsfield Photodump** | Uploads one avatar → generates same character in 7+ different scenes | Week of content from one character — batch variety | **P1** |
| **Higgsfield Recast / Face Swap** | Uploads source video + face photo, downloads face-swapped result | Place influencer in trending templates and memes | **P2** |
| **Higgsfield Style Transfer / Effects** | Applies visual styles, outfit swaps, relighting to existing content | Brand consistency, fashion variety, mood matching | **P2** |
| **Photopea Mockup Engine** | Launches Chromium, navigates to self-hosted Photopea, sends postMessage commands, receives exported images | Photopea has no REST API — browser automation is the only way | **P0** |
| **Platform Analytics Scraping** | Logs into social platforms, scrapes analytics dashboards, extracts engagement data | Some metrics not available via API (e.g., TikTok detailed demographics) | **P2** |
| **Trending Content Discovery** | Browses trending pages, scrapes hashtag feeds, captures competitor post data | Real-time trend data not available in any API | **P2** |
| **Visual Verification** | Takes screenshots of published posts to verify they look correct on the actual platform | QA evidence that content renders correctly | **P1** |

**Session Persistence Architecture** (CRITICAL for ChatGPT + Higgsfield):
```typescript
// Playwright sessions MUST persist cookies/localStorage to stay logged in
// Without this, every job requires a fresh login (slow, triggers captchas)

interface SessionConfig {
  // Each service gets its own persistent storage directory
  chatgpt: {
    storageDir: './sessions/chatgpt/',    // Cookies + localStorage persisted here
    loginUrl: 'https://chatgpt.com',
    sessionCheck: 'nav[aria-label="Chat history"]',  // Selector that proves we're logged in
    reloginTrigger: 'button:has-text("Log in")',     // Selector that means session expired
  },
  higgsfield: {
    storageDir: './sessions/higgsfield/',
    loginUrl: 'https://higgsfield.ai',
    sessionCheck: '[data-testid="user-menu"]',
    reloginTrigger: 'a[href="/login"]',
  },
  photopea: {
    storageDir: './sessions/photopea/',
    loginUrl: 'http://localhost:8887',    // Self-hosted Docker
    sessionCheck: '#app',                  // Photopea app loaded
    reloginTrigger: null,                  // No login required for self-hosted
  },
}
```

**Playwright Config**:
```typescript
// playwright.config.ts for workers
import { PlaywrightConfig } from './types';

export const config: PlaywrightConfig = {
  browser: 'chromium',
  headless: true,
  args: [
    '--no-sandbox',
    '--disable-setuid-sandbox',
    '--disable-gpu',
    '--disable-dev-shm-usage',  // Docker-friendly
  ],
  contextOptions: {
    viewport: { width: 1920, height: 1080 },
    userAgent: 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36',
    locale: 'en-US',
    storageState: undefined,  // Loaded per-service from SessionConfig.storageDir
  },
  pool: {
    maxContexts: 5,             // Max concurrent browser contexts
    idleTimeout: 300000,        // Close idle contexts after 5 min
    recycleAfter: 50,           // Recycle context after 50 jobs (memory leak prevention)
  },
};
```

**Dual-Access Fallback Pattern** (applies to both ChatGPT and Higgsfield):
```
1. Try Playwright browser session first (PRIMARY — cheaper, more features)
   ├── Session cookie valid? → Execute in browser → Download result → Done
   ├── Session expired? → Re-login via Playwright → Retry → Done
   └── Playwright fails (captcha, rate limit, DOM change)?
       ↓
2. Fall back to API (SECONDARY — more reliable, more expensive)
   ├── ChatGPT failed? → Call OpenAI gpt-image-1 API directly
   └── Higgsfield web failed? → Call Higgsfield Cloud API (hf-api-key + hf-secret)
```

---

*Strategy Brief v3.1 — Content Factory — Amenthyx AI Teams*
*Cost-First | No-Delete | Ask-When-Unsure | ai-team Branch | Merge-Gated | Auto-Synced | Dynamically Scaled | Evidence-Driven*
*Activate: `--team socialMedia --strategy STRATEGY.md`*
