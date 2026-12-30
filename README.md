# Know-Owl

**Know more. Understand deeper. Remember longer. Apply better.**

A mobile-first personal knowledge-management and learning-intelligence app:
capture information quickly, understand it in your own words, connect it,
recall it with spaced repetition, apply it in projects, and measure real
growth with evidence — not vanity metrics.

## Quick start

```bash
pnpm install
pnpm dev         # http://localhost:5173
pnpm build       # production build into dist/
pnpm preview     # preview the production build
pnpm test        # unit tests (SRS scheduler)
pnpm ai:dev      # optional: local AI engine (Wrangler, port 8787)
pnpm ai:deploy   # optional: deploy the AI engine free to Cloudflare
```

Create a local profile (optional PIN), and the app loads labelled demo
content you can remove in **Settings → Demo content**.

## Architecture

| Layer | Choice | Why |
|---|---|---|
| Frontend | React 18 + TypeScript + Vite | Small bundle, fast on low-end Android |
| Styling | Hand-written CSS design tokens (`src/index.css`) | No framework weight; one consistent system |
| Icons | Lucide | Consistent, accessible iconography |
| Data | Local-first (`localStorage` per profile) behind a store abstraction (`src/lib/store.tsx`) | Zero-cost, works fully offline, instant saves; a synced backend (Supabase/Postgres or Convex) can replace the persistence layer without touching the UI |
| PWA | `public/manifest.webmanifest` + `public/sw.js` | Installable, offline app shell |

**Design system:** restrained workspace UI with Inter/system typography,
warm-neutral surfaces, dark slate navigation, crisp borders, and a
personalizable accent color. The landing page uses a warmer editorial
palette and a sample product view; the signed-in workspace prioritizes
readability and dense, practical navigation.

**Codebase rules:** component-based (one component per responsibility,
small files under `src/components/` and `src/views/`), formatted with
Prettier (`npx prettier --write "src/**/*.{ts,tsx,css}"`).

### Data model

`src/types.ts` defines: Knowledge notes (with six independent mastery
dimensions — exposure, understanding, recall, application, teaching,
evidence — each 0–4), captures/inbox, roadmaps, learning sessions,
flashcards + review log, research papers, projects (with task lists),
resources, skills, private reflections, and content outputs.
Taxonomy (10 domains with subjects) lives in `src/lib/taxonomy.ts`.
The SRS scheduler (`src/lib/srs.ts`) uses intervals
0 → 1 → 3 → 7 → 14 → 30 → 90 days, adjusted by Again/Hard/Good/Easy.

### Portability

Export JSON, Markdown, structured CSV (notes), Anki TSV (flashcards) and
BibTeX (papers, Zotero-compatible) from the relevant screens. Import
Know-Owl JSON from Settings. Reflections are excluded from exports unless
you opt in.

## Features by module

- **Dashboard** — greeting, streak, due reviews, weekly activity,
  domain distribution, outstanding questions, next actions.
- **Capture** — one-tap inbox; convert to note / research question /
  project / reflection.
- **Library** — full note editor (definition, own-words explanation,
  principles, examples, applications, misconceptions, sources, open
  questions, evidence), search + domain/status/difficulty filters,
  mastery tracker, related-concept links.
- **Learn** — roadmaps with milestones and self-assessed progress;
  session logs (learned / understood / recalled / applied / evidence /
  next action).
- **Review** — flashcards (8 card types), Again/Hard/Good/Easy grading,
  Anki export.
- **Connections** — linked-concepts list on mobile, visual SVG graph.
- **Research** — paper records with critical assessment; BibTeX export.
- **Projects** — objectives, checkable tasks, milestones, evidence links.
- **Resources + Explore** — your reading list plus curated free starting
  points (MIT OCW, Khan Academy, 3Blue1Brown, arXiv, freeCodeCamp, Cisco
  NetAcad, DeepLearning.AI, ethereum.org, Investopedia). Verify details
  on the sites themselves.
- **Skills** — skill matrix with evidence-backed levels.
- **Finance** — education-only workspace; researching ≠ owning; no advice.
- **Reflect** — private daily/weekly/monthly reflections, decisions and
  lessons (PIN-gated when a profile PIN is set).
- **Outputs** — articles/tutorials/talks linked to their sources.
- **Progress** — explainable analytics that link back to records.

## Security & privacy notes (honest limitations)

- Profiles are **local to this device**: a PIN is casual privacy, not
  encryption, and there is no cross-device sync in this build. The data
  layer is isolated in `src/lib/store.tsx` so a backend with real auth
  (e.g. Supabase Row Level Security or Convex auth) can be dropped in.
- No data leaves the device. No analytics, no ads, no AI calls.
- Reflections are excluded from exports by default.

## Offline behaviour

The service worker caches the app shell and loaded assets. All records
are saved to `localStorage` synchronously on every change, so reads and
writes work offline and survive connectivity loss; there is no
server-conflict surface in this local-first build.

## AI engine (Cloudflare Workers AI — free)

`worker/index.js` is a standalone Cloudflare Worker using the Workers AI
binding (no API key). Free-plan Workers AI includes 10,000 neurons/day,
which suits short responses. Every prompt enforces the same rules:
**no fluff, plain words first, tiny example, verify don't trust.**

Deploy once (free Cloudflare account required):

```bash
pnpm wrangler login
pnpm ai:deploy
```

Then point the app at it by setting `VITE_AI_ENDPOINT` to your worker URL
(e.g. `https://know-owl-ai.<you>.workers.dev/api/ai`) before `pnpm build`,
or serve the app from the same origin so `/api/ai` resolves directly.
In local dev, run `pnpm ai:dev` next to `pnpm dev` — Vite proxies `/api`.

In the app, open any knowledge note → **AI tutor** panel:

| Action | What it does |
|---|---|
| Explain simply | 60-second plain-English version + one trap |
| Quiz me | 5 understanding questions, answers withheld |
| Make flashcards | 5 Q/A cards, savable into Review |
| Find my gaps | Prerequisites, confusions, next topics |
| Critique my explanation | Direct feedback on your own-words text |

Safeguards: AI output is labelled a suggestion, never auto-written into
notes, never marks mastery, and note text is sent only when you tap an
action. Without the worker deployed, the panel shows a clear message and
the app is fully functional offline.

## Roadmap

1. Optional synced backend (auth + Postgres via Supabase, or Convex)
   behind the existing store interface, keeping the offline cache.
2. File/image attachments for notes and evidence.
3. Optional, opt-in AI helpers (explain, generate questions) with clear
   labelling of AI-generated content — never auto-marking mastery.
4. Public knowledge portfolio (opt-in sharing).

## Testing

`npm test` runs Vitest unit tests for the SRS scheduler. Responsive
behaviour is designed mobile-first (bottom thumb nav ≥44px targets,
single-column → multi-column at 680px/900px) and should be spot-checked
at small-phone, large-phone, tablet and desktop widths.
