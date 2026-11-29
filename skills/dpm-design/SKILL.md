---
name: dpm-design
description: Use when building or restyling a page, component or theme that should look like dpm.lol or a similar dark esports stats dashboard (League of Legends tierlist, champion build page, player leaderboard, summoner profile, match history, LP/winrate stats, in-house / custom-game queue app with matchmaking and an in-house ranking), in plain HTML/CSS or in a Next.js + Tailwind v4 + shadcn/ui project.
---

# Dark Stats-Dashboard Style

## Overview

A dense, neutral-black data UI. Color is rationed: near-black surfaces, white
translucent borders, one periwinkle accent, and small saturated "data colors"
(cyan LP, gold, lavender KDA). Everything is small: 4–6px radius, 10–14px text,
Plus Jakarta Sans with +0.15px tracking. It reproduces the **visual style only**:
never copy a brand name, logo, or game artwork; use placeholders.

Files in this skill:
- [tokens.css](tokens.css): every token as plain CSS variables (no Tailwind needed).
- [globals.css](globals.css): the same theme for shadcn/ui v4 (`:root`/`.dark`, `@theme inline`, custom `black-*`/`purple-*`/`cyan-*`… scales, `text-bxs…text-hl`).
- [components.md](components.md): specs for every component (nav, search, cards, tables, leaderboard, tabs, segmented, chips, stat strip, charts, footer) mapped to shadcn/Radix, with all states. **Read the section you need before writing markup.**
- [example.html](example.html): standalone reference page built on tokens.css. Open it to see the target.

## Setup

**Plain HTML**: copy `tokens.css` next to the page, `<link rel="stylesheet" href="tokens.css">`, then use `var(--…)`.

**Next.js + shadcn (Tailwind v4)**:
1. Replace the theme part of `src/app/globals.css` with [globals.css](globals.css) (keep your `@import` lines).
2. Load the font in `layout.tsx`: `Plus_Jakarta_Sans({ subsets: ["latin"], variable: "--font-jakarta", weight: ["200","300","400","500","600","700","800"] })`, put `font.variable` and `dark` on `<html>`.
3. Teach `cn()` the custom font sizes, or `cn("text-bxs","text-black-300")` drops one class. In `src/lib/utils.ts`, pass this config to `extendTailwindMerge` (tailwind-merge) or `createCn` from `"cn/config"` (newer shadcn; replace the one-line `export { cn } from "cn"` with `export const cn = createCn(config)`):
   ```ts
   { extend: { classGroups: {
     "font-size": [{ text: ["bxs","bs","bm","bl","bxl","hxs","hs","hm","hl"] }] } } }
   ```
   If `src/components/ui/*` import `cn` straight from `"cn"`, they skip this config: in a `className` passed to a ui component, use Tailwind sizes (`text-[10px]`, `text-xs`, `text-sm`), not `text-bxs`/`text-bs`/`text-bm` (see the top of components.md).
4. Style through classes listed in components.md (`bg-black-800`, `border-white/10`, `text-bxs`, `data-[state=on]:bg-primary`…). Leave `src/components/ui/*` untouched; pass `className`.

## Quick reference

| Role | Value | Tailwind |
|---|---|---|
| Page bg | `#0d0f10` (+ faint radial glows) | `bg-black-800 bg-page-glow` |
| Body bg | same as page: `#0d0f10` | `bg-black-800` |
| Muted / table head | `#131619` | `bg-black-700`, `bg-muted` |
| Card / popover / select | `#1a1d21` | `bg-card`, `bg-black-600` |
| Raised / switch track | `#363a3d` | `bg-secondary` |
| Border | `rgb(255 255 255 / .10)`; strong `/.20` | `border-white/10` |
| Text | `#e8e8e8` body, `#fff` titles and shadcn component text (`--foreground`), `#cdcecf` secondary, `#9b9c9e` labels | `text-black-100`, `text-white`/`text-foreground`, `text-black-200/300` |
| Primary | `#a6b0f2` periwinkle, text on it `#060708` | `bg-primary text-primary-foreground` |
| Hover/row tint | `rgb(222 204 251 / .05 → .10)` | `bg-purple-200/5`, `/[0.08]`, `/10` |
| LP numbers | `#82dbf7` (big) / `#a1e4f9` | `text-cyan-500` / `text-cyan-400` |
| KDA | `#deccfb` always | `text-purple-200` |
| Premium CTA | `#ffd47d` fill, dark text | `bg-gold text-black-800` |
| Loss / win | `#f7665e` / `#a6b0f2` | `text-loss` / `text-primary` |
| Radius | 6px cards/inputs/region badges, 4px rows/tags/items, 8px search | `rounded-md`, `rounded`, `rounded-lg` |
| Font | Plus Jakarta Sans, 0.15px tracking | `font-sans tracking-body` |
| Type | 10 / 12 / 14 / 16 px body; 24 / 32 px headings | `text-bxs/bs/bm/bl`, `text-hs/hl` |

## Rules

1. **Neutral blacks only.** Backgrounds are `#0d0f10`/`#131619`/`#1a1d21`. No navy, no blue-tinted oklch, no slate. Hue comes only from accents and alpha tints.
2. **Translucency over new colors.** Hover = `purple-200/5`, rows = `purple-200/[0.08]`, ghost controls = `white/6`, borders = `white/10`. Do not invent mid-greys.
3. **One accent.** Active states (segmented item, underline tab, focus ring, switch) use periwinkle `#a6b0f2` with near-black text. No saturated violet (`#7c5cff`), no gradient text, no glowing buttons.
4. **Small and dense.** Radius ≤ 8px (never `rounded-xl`/`2xl` cards). Labels 10–12px, cell values 14px semibold, row height 42–44px. Leaderboard column headers are sentence case and muted. Uppercase is used only for: tierlist/matchup header rows (10px bold on `white/4`), 12px bold section titles in primary that head a panel or list (not the quiet column labels inside the build panel), select triggers, chips, toggle tabs (MATCHUPS/SYNERGIES) and the IMPORT tab.
5. **Data colors are fixed.** LP cyan, KDA lavender in rows (`text-purple-200`) and cyan on podium cards (`text-cyan-400`), premium gold, rank #1 `yellow-600`, #2 `black-200`, #3 `orange-600`, pros' names `yellow-400/90`. Numbers otherwise white. Do not color KDA/winrate **text** by thresholds (the winrate pill background tint of rule 6 is the only value-based color).
6. **Winrate = tinted track + pill.** (In-house last-5 squares are the only solid green/red, components.md §17.) `bg-purple-200/10` track with "615 W - 393 L" text, ending in a 42px pill tinted by value (`yellow-400/60`, `purple-300/60`, `cyan-500/60`, `black-400/60`). Never green/red progress bars.
7. **Lists are separate bars, not a bordered table.** Leaderboard rows: `rounded bg-purple-200/[0.08] border-t border-white/10`, `gap-1` between rows. Tierlist rows: `border-t border-white/[0.06]`, hover `white/[0.045]`, inside a `bg-black-800` panel.
8. **Page frame.** Every data page = glass header card (`bg-card-glass`, title + filter chip + 12px description, underline tabs at the bottom) → data panel (`bg-black-800 border-white/10 rounded-md`) whose **first row is the filter bar** (segmented role icons, selects, switch, search on the right), then the data. Home widgets end with a 6px glowing color bar (`bg-yellow-300|purple-300|cyan-300` + glow).
9. **Header.** Sticky, two rows on desktop: wordmark · Ctrl+K search (`bg-white/6 ring-1 ring-white/10 rounded-lg`) · gold CTA · ghost account button; then 14px nav links at 60% white with a 3px glowing primary underline on the active one. **Below `lg` (1024px, the only layout breakpoint)**: one 60px row = wordmark + search icon button + menu icon button (opens a `Sheet`); hide the nav row and the CTA. Any horizontally scrolling tab row hides its scrollbar (`[scrollbar-width:none] [&::-webkit-scrollbar]:hidden`).
10. **Badges are solid.** Region chips are solid fills (EUW `blue-500`, NA `purple-500`, EUNE `lime-800`, LAN `yellow-700`), 10px extrabold, `rounded-md`. Status tags are `/12` tints with same-hue text.
11. **Placeholders.** Avatars, champion, ability and item icons = `rounded` squares in `black-600` with initials or a neutral glyph. Runes and summoner spells are the only circles (components.md §11.1). Champion thumbnails in tables are wide (60×32).
12. **In-house app = its own rules.** Queue, match found, profile hub and in-house ranking follow components.md §17: score in purple `pts` (not cyan LP), gold Play button, ranking as one table without podium, borders `white/5`, page `bg-black-700` with no page glow.

## Common mistakes

| Mistake | Fix |
|---|---|
| Navy/blue page background, Geist/Inter | `#0d0f10` + Plus Jakarta Sans 0.15px |
| `rounded-xl` cards, big gradient podium cards | `rounded` / `rounded-md`, flat `bg-purple-200/5` + `border-white/10` |
| Gold/white LP, tiered KDA colors | LP `text-cyan-500`; KDA `text-purple-200` in rows, `text-cyan-400` on podium cards |
| Green/red W/L bar | Tinted track + winrate pill (rule 6) |
| Uppercase tracked eyebrow over a 48px title | Title 24px semibold in glass card; no eyebrow |
| Violet active pill with white text | `data-[state=on]:bg-primary text-primary-foreground` |
| Podium reordered 2-1-3, giant rank watermark | Keep 1-2-3 left→right; colored rank numeral 24px extrabold |
| Setting `--spacing: 1px` because the reference used it | Keep Tailwind's default; spacing values in components.md are standard |
| Editing `src/components/ui/*` for colors | Theme via globals.css + `className` |
| Outline region badges | Solid fills (rule 10) |
| `TooltipTrigger asChild` around `ToggleGroupItem`/`TabsTrigger`: the tooltip overwrites `data-state` with `closed`, so `data-[state=on]` styles never apply | Style both `data-[state=on]:` **and** `aria-checked:` / `aria-selected:`, or put the Tooltip on a wrapping `<span>` |
| `<SelectValue />` renders empty before the content mounts | Pass the label: `<SelectValue placeholder="All regions">{label}</SelectValue>` |
| Nav row scrolling with a visible scrollbar on mobile | Collapse header below `lg` (rule 9) |
| Color override ignored on a nova Tabs/Select/Switch (e.g. no active underline) | nova uses `data-active`/`data-checked`/`data-open` plus `dark:*` classes that win; repeat the override with `dark:` or add `!` (components.md §5) |
| `font-black` on rank numerals | The font stops at 800; use `font-extrabold` |
| Nested bordered cards on the build page | One tinted panel with columns (components.md §11.1) |
| Page scrolls sideways at 390 although the wide row sits in `overflow-x-auto` | Add `relative` to the scroll wrapper (absolute `sr-only` children escape it otherwise) and `min-w-0` to its grid/flex parent |

## Checklist before finishing

- Screenshot at 1440 and 390 and compare with [example.html](example.html) (if you cannot open a browser, say so and check widths by reasoning). Where example.html and components.md differ, components.md wins. At 390, `document.documentElement.scrollWidth` must equal 390 (no sideways scroll).
- Test a Next dev server at `http://localhost:<port>`, not `127.0.0.1`: Next dev blocks that origin, the page never hydrates and tooltips/selects/tabs look dead.
- Body font is Plus Jakarta Sans; no computed `border-radius` above 8px except switches/avatars dots.
- Every hover/active/focus uses the states in components.md §16.
- No brand name, logo, or game images in the output.
