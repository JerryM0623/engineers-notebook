# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

"工程师手记" (The Engineer's Notebook) — a personal technical blog built with VitePress. Content covers frontend, DevOps, and server topics through troubleshooting logs, learning notes, and project retrospectives (~30-50% code content).

**Design ethos:** A warm, structured engineering notebook that blends grid-paper aesthetics, IDE dark code panels, and print-magazine typography. Single accent color (rust red `#C75233`), restrained animation, zero-tracking.

The full design specification lives at `docs/spark/2025-06-05-engineers-notebook-design.md`.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Static site | VitePress (Vue 3 + TypeScript) |
| Backend API | Spring Boot (Java) + Spring Data JPA |
| Database | PostgreSQL 16 |
| Reverse proxy | Nginx (static files + /api/* → backend) |
| Deployment | Docker Compose (nginx + backend + postgres) |

## Project Structure (planned)

```
frontend/                  # VitePress static blog
├── entries/               # Markdown posts: YYYY-MM-DD-slug.md
├── .vitepress/
│   ├── config.ts
│   └── theme/             # Theme overrides
│       ├── index.ts
│       ├── style.css
│       ├── Layout.vue
│       ├── VPDoc.vue
│       ├── VPHome.vue
│       └── components/
└── public/fonts/          # Self-hosted woff2 (latin subset, ~115KB total)

backend/                   # Spring Boot REST API
├── src/main/java/com/blog/
│   ├── BlogApplication.java
│   ├── controller/ReactionController.java
│   ├── service/ReactionService.java
│   ├── repository/ReactionRepository.java
│   └── config/CorsConfig.java
└── Dockerfile

nginx/blog.conf
db/init.sql
docker-compose.yml
```

## Route Design

```
/                   Home — article timeline, latest first (20 posts)
/entries/[slug]     Article detail
/tags               Tag overview
/tags/[tag]         Articles filtered by tag
/about              About page (letter format)
/rss.xml            RSS feed
```

No pagination. Home shows 20 then "more entries" link. No infinite scroll.

## Commands

```bash
# Frontend
npm ci                    # Install dependencies
npx vitepress dev         # Dev server (hot reload)
npx vitepress build       # Production build → dist/

# Backend
./mvnw spring-boot:run    # Dev server (port 8080)
./mvnw package            # Build JAR

# Full stack (once Docker Compose is set up)
docker compose up -d      # Start all services
docker compose down       # Stop all services
```

## Design System

### Colors (six tokens, one accent)

| Token | Value | Role |
|-------|-------|------|
| `--color-paper` | `#FCFAF7` | Page background (warm white) |
| `--color-ink` | `#1E1E1E` | Body text (charcoal, not pure black) |
| `--color-rust` | `#C75233` | Sole accent color |
| `--color-card` | `#F3EFE9` | Card backgrounds |
| `--color-panel` | `#1A1D23` | Code block dark panel |
| `--color-grid` | `rgba(0,0,0,0.04)` | Background dot grid |

Rust red is the **only** accent color site-wide. No blues, greens, or other accents.

### Typography

Four font stacks, all self-hosted woff2 (latin subset only, Chinese uses system fonts):

- **Display** (headings): `'DM Serif Display', 'Noto Serif SC', 'Songti SC', 'SimSun', serif`
- **Body**: `'Crimson Text', 'Noto Serif SC', 'Songti SC', 'STSong', 'SimSun', serif`
- **UI** (nav/tags/dates): `'Work Sans', 'PingFang SC', 'Microsoft YaHei', sans-serif`
- **Mono** (code): `'JetBrains Mono', 'Cascadia Code', 'Fira Code', 'Consolas', monospace`

No Chinese web fonts loaded — zero external font requests.

### Background

A 4px dot grid via `radial-gradient` across the entire page, barely visible, hinting at grid paper.

### Animation Rules

- Article list: staggered fade-in (60ms delay per item, 400ms duration)
- Route change: light slide-up + fade (250ms)
- Link hover: color + underline (200ms)
- Reaction hover: border → rust
- Reaction click: solid rust fill, instant
- Principles: transitions on enter, instant on interaction, no exit animation, no parallax/scroll effects

## Layout: Three-Column

| Viewport | Layout |
|----------|--------|
| ≥1024px | Full three-column |
| 768–1023px | Two-column (right margin hidden) |
| <768px | Single-column (left sidebar → hamburger menu) |

**Left sidebar** changes context by page:
- Home: site identity + nav (Entries/Tags/About) + frequent tag cloud
- Article: article TOC (current heading highlighted) + "← back to entries"
- Tags: site identity + nav + full tag list with counts
- About: site identity + nav + empty/contact

**Article page** is the only page where the left sidebar changes structure (nav replaced by TOC).

## Margin Notes System

Custom Markdown containers that render in the right sidebar:

| Directive | Visual | Use |
|-----------|--------|-----|
| `:::note 相关链接` | Gray left border | External links, references |
| `:::note 术语` | Gray left border | Terminology explanations |
| `:::note 关键发现` | Rust left border | Key insights |

This is the site's signature design element — visualizes the "trace from a concrete problem to the whole system" thinking habit.

## Reaction System

- Two buttons at article bottom: 👍 有用 · 💡 有启发
- Both can be selected simultaneously; click again to deselect
- States: default (gray border) → hover (rust border) → clicked (solid rust fill)
- `GET /api/reactions/:slug` returns counts; `POST /api/reactions/:slug` increments
- `localStorage` marks voted articles to prevent duplicate voting from same browser
- Counts fetched client-side at runtime (no build-time dependency)

## Content Authoring Workflow

1. Write Markdown in any editor
2. Place in `frontend/entries/` as `YYYY-MM-DD-slug.md`
3. Frontmatter format:
   ```yaml
   ---
   title: 一次 Babel 转译失败引发的模块解析链路追踪
   date: 2025-11-20
   tags: [前端, Babel, pnpm]
   summary: 排查过程从 Babel plugin 一路追溯到 pnpm 的 hoist 策略
   ---
   ```
4. `git commit && git push` → CI auto-deploys

## Key Design Decisions

- VitePress over Next.js (cross-stack maintenance), Hexo (EJS), or Nuxt 3 (overkill)
- Spring Boot over Express/Fastify/NestJS (user knows Java backend)
- Docker Compose over bare JAR+systemd (user already manages 6-7 services this way)
- PostgreSQL 16 over H2 (migration pain), Cloudflare D1 (HTTP adapter), or Supabase (overkill)
- No pagination, no comments, no analytics — intentionally minimal
