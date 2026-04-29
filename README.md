# IdeaStack 🧠

> Your living idea vault. Capture raw thoughts via voice or text. Agentic AI structures, categorises, and cross-references them — so you never reinvent your own wheel.

Built for the **Women in AI × Build Club** competition.

---

## Tech Stack

| Layer | Tool |
|-------|------|
| Framework | Next.js 14 (App Router) |
| Styling | Tailwind CSS |
| State | Zustand (with localStorage persistence) |
| AI Structuring | Anthropic Claude API (claude-sonnet-4) |
| Collision Detection | OpenAI Embeddings + cosine similarity (keyword fallback) |
| Vault Chat | Claude API with RAG |
| Database | Supabase (Postgres + pgvector) |
| Auth | Supabase Auth |

---

## Quick Start

### 1. Clone and install

```bash
git clone <your-repo>
cd ideastack
npm install
```

### 2. Environment variables

```bash
cp .env.local.example .env.local
```

Fill in your keys in `.env.local`:

| Variable | Where to get it |
|----------|----------------|
| `ANTHROPIC_API_KEY` | [console.anthropic.com](https://console.anthropic.com) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase Dashboard → Settings → API |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase Dashboard → Settings → API |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase Dashboard → Settings → API |
| `OPENAI_API_KEY` | [platform.openai.com](https://platform.openai.com) *(optional — enables embedding-based collision)* |

### 3. Set up Supabase

1. Create a new project at [supabase.com](https://supabase.com)
2. Go to **SQL Editor** → **New Query**
3. Paste the entire contents of `supabase-schema.sql` and run it
4. This creates the `ideas`, `idea_tasks`, and `synthesis_proposals` tables with RLS and pgvector

### 4. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## Project Structure

```
src/
├── app/
│   ├── api/
│   │   ├── structure-idea/route.ts   # Claude: raw → structured card
│   │   ├── check-collision/route.ts  # Embeddings: find similar ideas
│   │   ├── vault-chat/route.ts       # Claude RAG: chat with your vault
│   │   └── synthesize/route.ts       # Claude: weekly synthesis agent
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── layout/
│   │   ├── Topbar.tsx
│   │   └── Sidebar.tsx
│   ├── capture/
│   │   └── CaptureWidget.tsx         # Voice + text capture
│   ├── collision/
│   │   └── CollisionAlert.tsx        # Collision detection UI
│   └── vault/
│       ├── VaultView.tsx             # Main content area
│       ├── IdeaCard.tsx              # Idea card component
│       ├── IdeaModal.tsx             # Slide-in detail panel
│       └── SynthesisView.tsx         # Weekly synthesis view
├── lib/
│   ├── store.ts                      # Zustand global state
│   ├── supabase.ts                   # Supabase clients
│   ├── seeds.ts                      # Onboarding seed ideas
│   └── utils.ts                      # Helpers
└── types/
    └── index.ts                      # All TypeScript types
```

---

## Features

### ✅ MVP (built)
- **Voice + text capture** — drop raw thoughts, structured instantly
- **Auto-architecture** — Claude extracts title, summary, expansion, tasks, tags, domain, tone, readiness
- **Semantic collision detection** — alerts when a new idea overlaps with an existing one
- **Idea lifecycle** — Seed → Active → Development → Paused → Deep Archive
- **Weekly synthesis** — AI proposes unexpected idea combinations
- **Vault search** — semantic search across all ideas
- **Vault Chat** — ask your vault questions conversationally
- **Persistent state** — ideas saved to localStorage (Supabase persistence ready)

### 🔜 V2
- Supabase auth (email + OAuth)
- Cloud sync across devices
- Cluster map (visual 3D canvas)
- Notion / Obsidian export
- IP trail PDF generator
- Team vaults
- Mobile app (PWA)
- Streak / gamification

---

## Deployment

```bash
# Vercel (recommended)
npx vercel

# Set environment variables in Vercel dashboard
# Add all vars from .env.local.example
```

---

## Competition

Built for **Women in AI × Build Club** — May 2025.

> "Women are disproportionately the idea-havers who get talked over, forgotten, or scooped. IdeaStack is your intellectual property trail — a living record that your ideas existed, when they existed."
