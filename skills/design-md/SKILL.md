---
name: design-md
description: Write or update a project's DESIGN.md from the ui-base template (palette mapped to shadcn variables, type, icons, radius/density, treatments, do/don't, approved screenshots) and generate its design tokens. Use when starting a UI project for Robert, changing its look, or approving screenshots. Owned by the Design bot.
---

# DESIGN.md (ui-base)

`DESIGN.md` is the single source of truth for one project's look. It lives at the project root, starts from `/home/box/ui-base/DESIGN.md.template`, and is turned into `src/design-tokens.css` by `npm run tokens`. Read the `ui-base` skill first; this skill only covers writing the file.

## Who
- Design writes and approves DESIGN.md and the approved screenshots. Dev builds from it and never changes the look without Design.
- Topic bots don't write it; they send Design the brief (what the app is for, who uses it, on which device).

## Steps
1. `cp DESIGN.md.template DESIGN.md` in the project (already copied with ui-base).
2. **Purpose**: one or two lines: what the app does, main user, main device (usually phone).
3. **Palette**: fill the Light and Dark tables. Every row is a shadcn CSS variable (`--background`, `--foreground`, `--primary`, `--muted`, `--accent`, `--destructive`, `--border`, `--ring`, `--chart-1..5`, ...) with a value (oklch preferred, hex OK) and its role. Keep the stock neutral value unless there is a reason; usually only `--primary`/`--accent` and maybe `--background` change. Check text contrast ≥ 4.5:1.
4. **Typography**: font family (Inter unless the brief needs otherwise; a second heading face only if Robert asked), scale, weights. Fonts load via @fontsource in design-tokens.css.
5. **Icons**: lucide, sizes, stroke.
6. **Radius / density**: `--radius`, control height, spacing, touch targets ≥ 44px on mobile.
7. **Treatments**: cards, borders, shadows, motion, selected/focus states — described with shadcn variants and Tailwind token classes, not custom CSS.
8. **Do / Don't**: project-specific rules, always including "nothing sticky/fixed on mobile" and "no hand styling outside design-tokens.css".
9. Run `npm run tokens`, then `npm run qa`; look at `qa/*-390.png` and `qa/*-1440.png`.
10. **Approved screenshots**: when Robert or Design approves, copy the qa shots to `qa-baseline/` (committed), list them with the date. Later QA runs use `npm run qa -- --baseline qa-baseline`.

## Rules
- No Google Stitch, no free-form mood prose or invented hex lists without variable mapping. Every colour must map to a shadcn variable.
- Never put styling in DESIGN.md that needs editing `src/components/ui/**` or `index.css`; if it can't be done with tokens + stock variants, flag it to Robert instead.
- Keep it short: one screen of text beats three.
