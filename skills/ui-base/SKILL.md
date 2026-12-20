---
name: ui-base
description: >-
  Use before building or changing any interactive UI app or web page for Robert.
  New apps start from /home/box/cafe-base (CAFE stack: Cloudflare, Alchemy,
  Foldkit, Effect + foldcn); older React apps stay on /home/box/ui-base.
---

# ui-base

Every UI project for Robert looks and behaves like one family.

- **New apps (since Nov 20 2026): `/home/box/cafe-base`**, the CAFE stack: Cloudflare runs it, Alchemy declares it, Foldkit draws the UI (Elm architecture on Effect), Effect types the work. Components: `@foldkit/ui` headless primitives + foldcn (shadcn-style, registry `@foldcn`). Bun + mise. Agent skills (rat-stack + Foldkit) live in its `.agents/skills`. Its README has the commands.
- **Existing React apps** (Adelaide food map, oot checklist) stay on `/home/box/ui-base` (Vite + React 19 + Tailwind v4 + shadcn base-nova) unless Robert asks for a port. The same rules apply there with `npm run qa`, `src/components/ui/**` and `src/design-tokens.css`.

## Who

- **Dev builds** every UI app. **Design** writes/approves each project's `DESIGN.md` and reviews what's live afterwards. **Topic bots** (Gamer, trip bots, etc.) don't build UI; they hand Dev the brief and data. Small UI fixes go straight from the asking bot to Dev, with no relay through other bots or background runs when it can be avoided.

## Design is async, never a blocker

- Dev ships any change Robert asked for once tests, build and qa pass. No waiting on Design, and no asking Robert for a yes because a design gate (old or new) fails.
- Design reviews the live build afterwards (ui-fundamentals-gate) and sends Dev fixes as a follow-up handoff.
- Give realistic estimates, not padded ones. A one-line toggle or style fix is minutes, not half an hour.

## Rules (cafe-base)

1. **Start from cafe-base.** `mkdir /workspace/<project> && cd /home/box/cafe-base && git ls-files -z | xargs -0 cp --parents -t /workspace/<project>/`, then in the project `mise trust && mise install`, `git init`. Register the folder with T3 (`t3_project_create`) before any T3 run. Never raw HTML, never a fresh init, never a copy of another app's CSS.
2. **DESIGN.md first** for a new project (written by Design), then `bun run tokens` → `src/ui/design-tokens.css`. After that, work only on tokens and layout.
3. **Never edit `src/ui/components/ui/**`** or hand-style: no raw colours, inline styles or `!important`. Need a component? `bunx shadcn@latest add @foldcn/<name>`, then refresh `scripts/stock-hashes.json` (see README). Ugly result → fix DESIGN.md/tokens or rebuild the layout.
4. **Nothing sticky or fixed on mobile** (<768px) except overlays (dialog, sheet, drawer, popover, toast).
5. **QA before "live":** `mise run check`, `mise run build`, `bun run qa` (add `-- --baseline qa-baseline` once there are approved shots). Look at `qa/*-390.png` and `qa/*-1440.png`.
6. **Deploy** with `alchemy deploy` (Cloudflare account <CLOUDFLARE_ACCOUNT_ID>). Every update to Robert includes the live link + the 390px screenshot.
7. **Pages (Grok canvas) are only for read-only reports.** Anything stateful or interactive goes on cafe-base.

## Paste into every T3 brief that touches UI

> UI rules: this project was copied from /home/box/cafe-base (CAFE: Cloudflare, Alchemy, Foldkit, Effect). Read its README.md, AGENTS.md, src/ui/AGENTS.md, DESIGN.md and the relevant .agents/skills first. Do not edit src/ui/components/ui/\*\*; all look changes go in DESIGN.md + `bun run tokens` (src/ui/design-tokens.css). Use foldcn components and Tailwind token classes only — no raw colours, inline styles or !important. Nothing position sticky/fixed below 768px except overlays. Add components only via `bunx shadcn@latest add @foldcn/<name>` and refresh stock hashes. Finish with `mise run check`, `mise run build` and `bun run qa` (with `-- --baseline qa-baseline` if it exists); all must PASS. Report the output and the paths of the 390 and 1440 screenshots.
