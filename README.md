# dpm-design — a dark esports stats-dashboard style skill

An agent skill that teaches Claude (or any agent that reads `SKILL.md`) to build
pages in the visual style of [dpm.lol](https://dpm.lol): a dense, neutral-black
data UI with translucent borders, one periwinkle accent and small saturated
"data colors" (cyan LP, lavender KDA, gold CTA).

It reproduces the **style only**. The skill contains no logo, no brand name used
as branding, and no game artwork; every example uses placeholders.

![Leaderboard built with the skill (Next.js + shadcn/ui)](docs/screenshots/final-next-leaderboard-1440.png)

## What's inside

```
skills/dpm-design/
├── SKILL.md        overview, setup, quick-reference tokens, rules, common mistakes, checklist
├── tokens.css      every token as plain CSS variables (no Tailwind needed)
├── globals.css     the same theme for shadcn/ui v4 + Tailwind v4 (:root/.dark, @theme inline,
│                   black-0..900 / purple / blue / cyan / yellow / gold palettes, text-bxs..text-hl)
├── components.md   specs for nav, Ctrl+K search, cards, tabs, segmented controls, selects,
│                   chips, tierlist/leaderboard tables, stat strip, build page, charts, footer,
│                   in-house app screens (queue, match found, profile hub, in-house ranking),
│                   mapped to shadcn/Radix with hover, focus-visible and data-state styles
└── example.html    standalone demo page built on tokens.css
```

It works in two setups:

- **Plain HTML/CSS**: link `tokens.css` and use the `var(--…)` tokens.
- **Next.js + Tailwind v4 + shadcn/ui** (tested with the radix `nova` style):
  replace the theme part of `globals.css`, load Plus Jakarta Sans, and style
  through the classes in `components.md`. It documents the nova quirks found in
  testing (`dark:` overrides that win, the tooltip arrow, `cn` and custom font sizes).

## Install

With the [skills CLI](https://skills.sh):

```bash
npx skills add Alexis-Gontier/dpm-design-skill
```

Or copy `skills/dpm-design/` into `.claude/skills/` (project) or
`~/.claude/skills/` (personal). Claude loads it when you ask for a page that
should look like dpm.lol or a similar dark esports stats dashboard (tierlist,
champion build, leaderboard, profile, match history) or an in-house / custom-game
queue app (queue card, match found, profile hub, in-house ranking).

## How it was built and tested

Values were measured on the reference site with Playwright (`getComputedStyle`,
CSS variables, desktop 1440px and mobile 390px). The skill was then written
test-first, following the RED/GREEN/REFACTOR approach for skills:

1. **RED**: an agent without the skill built "a player leaderboard page in the
   style of dpm.lol", in plain HTML and in a Next.js + shadcn project. Typical
   misses: navy background, Inter/Geist, 12px+ radii, saturated violet active
   states, green/red W/L bars, gold or white LP, bordered tables, gradient
   podium cards, no glass header card or Ctrl+K search.
2. **GREEN**: the skill was written to fix those gaps and the same task rerun.
3. **REFACTOR**: a second page type (champion build page) and several reruns
   closed the remaining gaps: runes as circles, nova specificity, mobile
   header and overflow, tooltip and select states.

Final runs with the skill:

| | Desktop 1440 | Mobile 390 |
|---|---|---|
| Leaderboard, plain HTML | ![](docs/screenshots/final-html-leaderboard-1440.png) | ![](docs/screenshots/final-html-leaderboard-390.png) |
| Leaderboard, Next.js + shadcn | ![](docs/screenshots/final-next-leaderboard-1440.png) | ![](docs/screenshots/final-next-leaderboard-390.png) |
| Champion build page, Next.js + shadcn | ![](docs/screenshots/final-next-build-1440.png) | ![](docs/screenshots/final-next-build-390.png) |
| In-house app (landing, queue, match found, ranking), plain HTML | ![](docs/screenshots/inhouse-html-1440.png) | ![](docs/screenshots/inhouse-html-390.png) |
| `example.html` | ![](docs/screenshots/example-1440.png) | ![](docs/screenshots/example-390.png) |

All names and numbers in the screenshots are placeholders.

## Disclaimer

Independent project, not affiliated with or endorsed by dpm.lol or Riot Games.
League of Legends is a trademark of Riot Games, Inc.

## License

[MIT](LICENSE)
