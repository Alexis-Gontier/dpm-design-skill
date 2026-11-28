# Component specs

Every value below was measured on the reference site with `getComputedStyle`.
Tailwind classes assume the theme from [globals.css](globals.css) (standard
`--spacing: 0.25rem`, so `p-4` = 16px). Pure-CSS equivalents use [tokens.css](tokens.css).

**Font-size classes.** On your own markup use the custom scale (`text-bxs` 10px, `text-bs` 12px, `text-bm` 14px…). In a `className` passed to a shadcn ui component (`TabsTrigger`, `ToggleGroupItem`, `SelectTrigger`, `SelectItem`, `Button`, `Badge`, `TooltipContent`…) use Tailwind's own sizes instead, because the ui files' `cn` may not know the custom scale: 10px `text-[10px]`, 12px `text-xs`, 14px `text-sm`, 16px `text-base`. This file follows that rule.

## Contents
1. Page shell (background, container, section rhythm)
2. Site header + NavigationMenu
3. Search bar → Command + Dialog (Ctrl+K)
4. Cards: panel card, glass header card, tile, colored footer bar
5. Tabs: underline page tabs, pill tabs, build tabs
6. Segmented control → ToggleGroup
7. Select / dropdown triggers, Switch, help dot
8. Chips & badges (region, winrate pill, status tags, NEW, PRO, tier)
9. Tierlist table → Table
10. Leaderboard (podium cards + bar rows)
11. Stat strip · 11.1 Champion build page (runes, items, skill order, matchups)
12. Charts (line/area, gauge, rank colors)
13. Match row (win/loss tint)
14. Buttons (gold CTA, ghost, primary)
15. Footer
16. Radix state & focus cheat-sheet

---

## 1. Page shell

| Part | Tailwind | Values |
|---|---|---|
| `body` / page | `bg-black-800 bg-page-glow text-black-100 font-sans tracking-body` | `#0d0f10` + very soft radial glows (purple left, gold right, blue bottom), text `#e8e8e8`, Plus Jakarta Sans, 16/24, letter-spacing 0.15px. (`#131619` = `bg-muted`, only for hovers and inner wells.) |
| Container | `mx-auto w-full max-w-[1104px] px-4 xl:px-0` | content column ≈ 1104px (header/page), home grid `max-w-7xl` (1280) |
| Section gap | `flex flex-col gap-5` (inside pages), `gap-12` (home sections) | 20px / 48px |
| Section title (h2) | `text-2xl font-bold tracking-tight text-foreground` + subtitle `text-sm font-medium text-muted-foreground` inline | 24px/700/-0.6px; subtitle 14px/500 `#9b9c9e` |

Never use a blue/navy page background. Neutral near-black only; color comes from
small accents and translucent tints.

## 2. Site header + NavigationMenu

shadcn: `NavigationMenu` (`data-slot="navigation-menu"`), `DropdownMenu` for the account button.

- `<header class="sticky top-0 z-50 bg-black-800/90 backdrop-blur border-b border-white/5">`
- Row 1 (desktop, 52px): wordmark · search bar (flex-1, see §3) · gold CTA · account ghost button.
- Row 2: nav links, 14px/500, color `foreground/60` → hover `bg-muted` (`#131619`) and `text-foreground`; `h-[46px] px-3`.
- **Active indicator**: absolute `h-[3px] w-3/5 left-1/2 -translate-x-1/2 bottom-0 rounded-t-full bg-primary` + `shadow-[inset_0_1px_0_0_rgba(255,255,255,0.4),0_-1px_10px_1px_rgba(1,106,255,0.7)]`. Slides with `transition-[transform,width] duration-300 ease-[cubic-bezier(0.32,0.72,0,1)]`. Active link text = `text-foreground` 600.
- "NEW" tag next to a link: `rounded px-1 text-[10px] font-bold bg-primary text-primary-foreground` (periwinkle fill, dark text).
- Vertical divider between link groups: `h-4 w-px bg-white/15`.
- **Mobile (< lg)**: single row `h-[60px]`: wordmark, then `ml-auto` two icon buttons `size-10 rounded-md hover:bg-foreground/6` (lucide `Search` opens the CommandDialog, `Menu` opens a `Sheet side="right"` with the nav links stacked `h-11 px-4 text-bm`). Nav row and gold CTA are hidden.
- Radix states: `NavigationMenuTrigger` → `data-[state=open]:bg-muted/50`; `NavigationMenuContent` popover `bg-popover border border-border rounded-md shadow-sm`.

## 3. Search bar → Command + Dialog

Sizes (pick by placement):

| Placement | Size |
|---|---|
| Header row (default) | `h-[34px] px-3 text-bm rounded-lg`, flex-1, max-w-[660px] |
| Home hero (centered under a big wordmark) | `h-12 px-5 text-base rounded-lg`, max-w-xl |
| Filter bar, right side | `h-8 w-60 px-2.5 text-bs rounded-md border border-white/10 bg-transparent` |
| Inside a section header (e.g. matchups) | `h-6 w-[130px] px-2 text-bxs rounded-md border border-white/10 bg-black-600/80` |

Header/hero trigger (a `<button>` that opens a `CommandDialog`):
```
flex w-full items-center gap-3 rounded-lg
bg-foreground/6 ring-1 ring-foreground/10 backdrop-blur-sm
hover:bg-foreground/9 hover:ring-foreground/15 transition-[background-color,box-shadow]
```
- Icon: lucide `Search`, `text-muted-foreground`.
- Placeholder text: 16px/500 `text-muted-foreground`, truncate.
- Kbd: `ml-auto h-5 rounded px-1.5 font-sans text-[11px] font-semibold bg-foreground/6 text-muted-foreground` → "Ctrl+K". Add `font-sans`: browsers default `<kbd>` to monospace.
- Dialog: `bg-popover` (#1a1d21), `border-border`, `rounded-lg` (nova's `CommandDialog` ships `rounded-xl`; the theme caps `xl` at 8px); `CommandItem` `data-[selected=true]:bg-purple-200/10`, group headings 10px bold uppercase `text-muted-foreground`.

## 4. Cards

### Panel card (home widgets, "Tierlist & Builds" box)
```
flex flex-col items-center gap-2 rounded-md border border-white/10 bg-black-600/40
```
- Title link: `w-full flex justify-center items-center gap-1 py-1 rounded-t-md text-bl font-bold text-black-200 hover:text-white hover:bg-purple-200/5` + `ChevronRight size-4`.
- **Colored footer bar** (signature): last child
  `w-full rounded-b-md py-[3px] bg-yellow-300 | bg-purple-300 | bg-cyan-300 shadow-[0_0_12px_0_rgba(222,204,251,0.1)]` — a 6px tall glowing strip, one accent per card.

### Glass header card (top of tierlist / leaderboard / build pages)
```
overflow-hidden rounded-md border border-white/10 bg-card-glass backdrop-blur-[12px]
```
- Inner: `px-6 lg:px-10 pt-6`; title `text-hs font-semibold text-black-100` (24px/600) + chip (see §8 "filter chip"); description `text-bs text-black-200 max-w-[600px]` (12px/18).
- Optional right block: label `text-bxs font-bold uppercase tracking-wide text-black-300` + value `text-hs font-bold text-yellow-400`.
- Bottom: `border-t border-white/10` then underline tabs (§5).

### Data panel (holds tables)
`flex flex-col gap-4 rounded-md border border-white/10 bg-black-800 px-4 py-3`.

### Tile (icon grid)
`flex flex-col items-center gap-1 p-2 rounded-lg border border-white/10 bg-purple-200/5 hover:bg-purple-200/15 hover:border-white/20 duration-200`, label `text-bxs font-semibold text-black-200 group-hover:text-white`.

### Promo banner
`rounded-md border border-white/10 bg-black-800/40 px-10 py-3 hover:bg-black-700/30`, headline 14px/800 uppercase with first word in `text-primary`.

## 5. Tabs

shadcn `Tabs` (Radix: `data-state="active" | "inactive"`).

### Underline page tabs (inside glass header card)
```
TabsList:    flex gap-[5px] bg-transparent p-0 h-auto overflow-x-auto [scrollbar-width:none] [&::-webkit-scrollbar]:hidden
TabsTrigger: border-b-2 border-transparent px-[13px] pt-2.5 pb-3 text-[13px] leading-5 font-medium
             text-black-200 hover:text-white rounded-none
             data-[state=active]:text-white data-[state=active]:border-b-blue-300
             dark:data-[state=active]:bg-transparent dark:data-[state=active]:border-b-blue-300
             data-[state=active]:shadow-none
```
(blue-300 = `#a6b0f2`, 2px, no glow.) With nova, the underline is drawn by an `after:` pseudo-element and the trigger has `flex-1` plus a fixed height: add `flex-none h-auto! shadow-none! after:hidden` and `!` on the border classes. nova components ship their own `dark:*` classes (`TabsTrigger` `dark:data-active:*`, `SelectTrigger` `dark:bg-input/30`, `Switch` `dark:data-unchecked:bg-input/80`…). Under `.dark` a plain class loses to them: repeat each color override with the `dark:` prefix (or `!`) and check the computed style in the browser.

### Pill tabs (region switch EUW/KR/NA, Toutes/Solo/Flex)
```
TabsTrigger: rounded px-3 py-2 text-sm font-semibold text-black-300 hover:text-black-200
             data-[state=active]:bg-black-800/60 data-[state=active]:text-white
```
Variant used on profile filters: active = `bg-primary/12 border border-primary/16 text-foreground`, inactive `border-transparent text-muted-foreground`, `h-7 px-3 text-[13px] font-semibold rounded-sm`.

### Uppercase toggle tabs (MATCHUPS / SYNERGIES)
`h-7 px-5 rounded border border-white/10 text-xs font-semibold uppercase text-black-300 data-[state=active]:bg-black-600 data-[state=active]:text-blue-200`.

### Build tabs (folder tabs above a panel)
`rounded-t border-t border-x px-3 py-2 text-xs font-semibold text-black-200 data-[state=active]:text-white` (label 12px semibold); active `border-white/20 bg-purple-200/10`; inactive `border-white/10 bg-black-600/30 opacity-80 hover:opacity-100 hover:bg-purple-200/10`. Winrate chip inside: `rounded px-1 py-0.5 text-xs font-extrabold bg-white/10 text-blue-300/90`.

## 6. Segmented control → ToggleGroup

Use shadcn `ToggleGroup type="single"` (Radix: items get `data-state="on" | "off"`).
```
ToggleGroup:     flex w-fit items-center gap-0.5 rounded-md border border-border bg-card p-0.5 shadow-sm
ToggleGroupItem: h-[26px] px-2 rounded-sm text-xs font-semibold text-muted-foreground
                 hover:bg-card hover:text-foreground
                 data-[state=on]:bg-primary data-[state=on]:text-primary-foreground
                 aria-checked:bg-primary aria-checked:text-primary-foreground
                 focus-visible:ring-2 focus-visible:ring-primary/60 focus-visible:ring-offset-2 focus-visible:ring-offset-background
```
- Why both selectors: single-mode items carry `role="radio" aria-checked`. If you wrap an item in `<TooltipTrigger asChild>`, Radix merges the tooltip's `data-state="closed"` over `data-state="on"`; only `aria-checked` survives. Same for `TabsTrigger` (`aria-selected:`).
- Role filters = icon-only items (`size-[26px]`, icon 18px); "All" item uses an asterisk icon on list pages (tierlist, leaderboard). On a champion page, show only that champion's roles (with pick % caption), no "All".
- Optional caption under each role icon: `text-[10px] text-black-300` pick %.
- Active fill is **periwinkle `#a6b0f2` with near-black text** — not violet, not white text.

## 7. Selects, Switch, help dot

**Select trigger** (rank / region / patch): `h-8 rounded-md border border-border bg-card px-2 text-[10px] font-semibold uppercase text-white shadow-sm hover:bg-secondary data-[state=open]:bg-secondary focus-visible:border-primary focus-visible:ring-1 focus-visible:ring-primary/50` + a `ChevronDown size-4 opacity-70` (nova's `SelectTrigger` already renders it: do not add a second one). Leading icon (globe / rank emblem) `size-4`. Always give the trigger visible text: `<SelectValue placeholder="All regions">{currentLabel}</SelectValue>` (a bare `<SelectValue />` can render empty until the content mounts).
`SelectContent`: `bg-popover border-border rounded-md`; `SelectItem` `text-xs focus:bg-purple-200/10! focus:text-white! focus:**:text-white! data-[state=checked]:text-primary`. nova's item ships `focus:bg-accent` (lavender fill) and `not-data-[variant=destructive]:focus:**:text-accent-foreground`; only the `!` overrides beat them.

**Switch**: small pill (nova ≈ 32×18). With shadcn keep the component's geometry, do not resize it, only recolor: `className="data-[state=unchecked]:bg-secondary data-[state=checked]:bg-primary"` (nova paints the checked thumb `primary-foreground`, i.e. dark: accept it, do not edit `ui/switch.tsx`). Plain CSS: track 36×20 `rounded-full bg-secondary p-0.5`, thumb 16px white, `translateX(16px)` when checked. Label next to it: `text-[10px] font-bold uppercase text-black-200`.

**Help dot (Tooltip trigger)**: `size-5 scale-75 rounded-full border border-black-500/70 bg-black-700/90 text-bs font-semibold text-black-200 cursor-help` with "?". Wrap the page in one `<TooltipProvider delayDuration={150}>` (nova's `Tooltip` has none). `TooltipContent`: `bg-popover text-foreground border border-border text-xs rounded-md px-2 py-1 [&>span:has(svg)]:hidden`. The last class hides nova's arrow: it is painted `bg-foreground` (white) and cannot be recolored through `className`. The reference tooltips have no arrow.

**Inline searches**: see the size table in §3.

## 8. Chips & badges (shadcn `Badge`)

| Chip | Classes |
|---|---|
| Region (EUW/NA/KR…) | `rounded-md px-1.5 py-1 text-bxs font-extrabold text-black-100` + **solid** fill: EUW `bg-blue-500`, NA `bg-purple-500`, EUNE `bg-lime-800`, LAN/LAS `bg-yellow-700`, KR `bg-red-600/80`, BR `bg-green-600/70` |
| Winrate pill | `min-w-[42px] rounded py-0.5 text-center text-bs font-extrabold text-white` + tint by value: ≥60% `bg-yellow-400/60`, 56–59% `bg-purple-300/60`, 52–55% `bg-cyan-500/60`, ≤51% `bg-black-400/60` |
| Filter chip in title | `rounded bg-white/10 px-2 py-0.5 text-bxs font-bold uppercase text-black-100` ("EMERALD+, 16.23") |
| Status tag (wins/losses/LP) | `rounded px-2 py-1 text-[11px] font-bold` — loss `bg-destructive/12 text-[#f7665e]`, win `bg-chart-1/12 text-chart-1`, neutral `bg-muted/70 text-muted-foreground` |
| PRO | `h-5 rounded px-2 text-[10px] font-bold bg-yellow-500/15 text-yellow-400` |
| MVP / gold | `rounded px-1.5 py-0.5 text-[10px] font-bold bg-gold/12 text-gold` |
| NEW (nav) | `rounded px-1 text-[10px] font-bold bg-primary text-primary-foreground` |
| NEW (footer) | `rounded-full px-1.5 text-[9px] font-bold uppercase bg-primary/15 text-primary` |
| Tier shield | SVG shield 22–27px wide, aspect 40/44, letter centered 700. S+/S = gold fill `#ffd147` dark letter (S+) or purple `#9c67f4` light letter (S); A = blue-400; B = cyan-600; C/D = black-400 |

## 9. Tierlist table → Table

Use shadcn `Table` (or CSS grid rows with the same look; the reference uses grid `<a>` rows so whole row is a link).
```
TableHeader row: bg-white/[0.04] py-2 text-bxs font-bold uppercase tracking-wide text-black-300 (no border)
TableRow:        h-11 border-t border-white/[0.06] hover:bg-white/[0.045] transition-colors duration-150
TableCell:       text-center, numbers text-bm font-semibold text-black-100
```
- Rank cell: `text-bm font-semibold tabular-nums text-black-300`.
- Champion cell: thumbnail `h-8 w-[60px] rounded bg-black-700 object-cover` (wide crop!) + name `text-bm font-bold text-black-100`.
- Lane cell: role icon 16px `text-black-300` + `text-bxs font-semibold text-black-300` share %.
- Winrate cell: value `text-bm font-semibold` + delta under it `text-[10px] leading-3 font-semibold text-black-300` (e.g. "-0.3%").
- Games: `text-bs text-black-200`.
- Sorted column header: `text-white` + ▼ caret, plus help dot.
- Home mini-table variant: rows `py-1.5 rounded px-0.5 hover:bg-purple-200/5`, separated by `<Separator class="bg-white/10">`, header `text-bxs font-extralight` (200 weight!).

## 10. Leaderboard

All of it lives in ONE data panel: filter bar → podium → header row → rows.

### Podium (top 3), grid `lg:grid-cols-3 gap-4`
```
card: relative flex h-[220px] flex-col items-center justify-between gap-2 overflow-hidden
      rounded border border-white/10 bg-purple-200/5 px-1 py-3
```
- Top row: rank numeral `text-hs font-extrabold tabular-nums` (#1 `text-yellow-600`, #2 `text-black-200`, #3 `text-orange-600`) · region badge · avatar 44px `rounded` · name `text-bl font-bold` + tag `text-[11px] font-semibold text-black-300` · role icon + %.
- Center: rank emblem 32px + **LP `text-hl font-bold text-cyan-500`** (32px) "5103 LP"; below `text-bs font-bold` "299 W - 163 L (65%)" with W/L letters `text-bxs font-normal`.
- Bottom row: games `text-bm font-bold` + label `text-bxs text-black-300` · 4 champion icons 24px rounded · KDA `text-bm font-bold text-cyan-400` + label "kda" lowercase.

### Rows (rank 4+) — separate rounded bars, not a bordered table
```
list:   flex flex-col gap-1
cols:   grid-cols-[40px_minmax(0,2.6fr)_70px_120px_minmax(0,2fr)_60px_124px]
        (rank · player · role · LP · winrate · KDA · best champions); same template on header and rows
header: grid <cols> gap-x-4 px-4 text-bs font-semibold text-black-300   (sentence case!)
row:    grid <cols> items-center gap-x-4 rounded border-t border-white/10
        bg-purple-200/[0.08] px-3 py-0.5 h-[42px] animate-fade-in
```
- Rank `text-bl font-bold tabular-nums text-black-200 min-w-10 text-center`.
- Player: region badge + avatar 32px `rounded` + name `text-bm font-bold` (pros/streamers `text-yellow-400/90`, others `text-black-100`) / sub-line `text-[11px] font-semibold text-black-300` (team or #tag, with tiny icon).
- Role: icon + `text-bxs text-black-300` %.
- Rank: emblem 24px + `text-bl font-bold text-cyan-500` "4445 LP".
- **Winrate bar**: `flex items-center justify-between rounded overflow-hidden bg-purple-200/10 text-bs` → left `font-bold` "615 W - 393 L" (letters `text-bxs font-normal`), right winrate pill (§8) flush right with `rounded-none py-1`.
- KDA `text-bm font-semibold text-purple-200` (#deccfb), always this color.
- Best champions: 4 × 28px `rounded` icons, gap 4px.
- **Below `lg`**: rows use `grid-cols-[32px_minmax(0,1fr)_auto_auto]` (rank · player · LP · winrate pill only), `h-[52px]`; hide role, W-L text, KDA and champions. Podium stacks to one column.

## 11. Stat strip (champion page)

```
grid grid-cols-3 lg:grid-cols-6 items-center gap-y-3 overflow-hidden rounded-md
border-t border-white/10 bg-purple-200/[0.04] pt-1 text-center
```
- Value: `text-hs font-semibold text-black-100` (24px) with unit `%` in `text-bm text-black-300`; "1 / 42" pattern = big first number + small `/ 42`.
- Label under: `text-bxs text-black-300` lowercase ("winrate", "pickrate").
- First cell = tier shield 30px + label "tier".
- **Footer glow bar**: last child spanning all cols `h-1 rounded-b bg-purple-300 shadow-[0_0_12px_0_rgba(222,204,251,0.32)]`.

## 11.1 Champion build page

Order: glass header card → data panel (first row = filter bar, then stat strip §11) → build folder tabs → one build panel → matchups panel. Placeholder names: "Champion X", "Tree A/B", "Spell 1/2", item codes "A1".

- **Header card** (§4 glass): champion square 64px `rounded` placeholder; name `text-hs font-semibold text-white`; role + patch chips; ability squares 28px `rounded` with a 10px key letter badge (`absolute -bottom-1 -right-1 rounded-sm bg-black-800 px-1 text-[9px] font-bold`).
- **Build folder tabs**: exactly §5 "Build tabs", sitting on the panel. Row = `flex items-end gap-2`: tabs in a `min-w-0 flex-1 overflow-x-auto` (scrollbar hidden) box, IMPORT `shrink-0` outside it, so it never covers a tab on mobile. A gold "IMPORT" tab on the right: `bg-gold text-black-800 rounded-t-md font-bold uppercase text-bxs`.
- **Build panel**: ONE tinted surface `rounded-b-md rounded-tr-md bg-purple-200/[0.04] border-t border-white/10 p-4`, split into columns with `grid gap-6 lg:grid-cols-[1fr_1fr_1.4fr]` (runes | items | skills; stacked below `lg`). No nested cards or per-section borders. The 18-level skill grid sits in its own `overflow-x-auto` box so the page never scrolls sideways at 390px.
- **Two kinds of labels.** Inside the build panel, column labels are quiet: `text-bs font-light text-black-200 opacity-80 text-center mb-2` ("Runes", "Starting items", "Core build"); tree names under them `text-bxs font-bold uppercase text-black-300`. A title that heads a separate panel or list ("Best matchups", "Hard matchups") is a section title: `text-bs font-bold uppercase text-primary` (SKILL.md rule 4).
- **Runes = circles** (the one exception to square icons): rows of `size-8 rounded-full` per tree, keystone row `size-11` for every keystone, selected or not. Selected = full color (placeholder fill: one hue per tree, e.g. `bg-yellow-400` for tree A, `bg-cyan-400` for tree B) + keystone `ring-2 ring-blue-300`; unselected `opacity-30 grayscale-[0.4]`. Shards `size-5 rounded-full`. Summoner spells `size-8 rounded-full` too.
- **Item path**: 36px `rounded` squares, `ChevronRight` 12px `text-black-400` between; under each, cost `text-bxs text-gold`. Winrate/games line under the path: `text-bxs text-black-300` with the value `text-white font-semibold`.
- **Skill order**: 3 chips for the max order (`h-7 px-2 rounded bg-white/6 text-bs font-semibold` + key letter badge), `ChevronRight` between; the 18-level grid uses 20px cells `rounded-sm`, filled cell `bg-blue-300 text-black-900 text-[10px] font-bold`, empty `bg-white/[0.04]`.
- **Matchups**: toggle tabs MATCHUPS / SYNERGIES exactly as §5 "Uppercase toggle tabs"; list header row uppercase 10px bold `text-black-300` on `bg-white/[0.04]` (tierlist style); rows as tierlist rows (§9) with winrate pill (§8).

## 12. Charts (shadcn `Chart` / Recharts)

- Palette: `--chart-1 #4d62e5`, `--chart-2 #7c35f1`, `--chart-3 #82dbf7`, `--chart-4 #b6f09c`, `--chart-5 #ffd47d`.
- LP history (area): stroke 2px, gradient stroke by rank color (`--rank-*`), fill linear `rank-challenger @15% → rank-diamond @0%` top→bottom; grid lines `stroke-white/10 strokeDasharray="3 3"`, no axis lines, ticks `text-[10px] fill-black-300`. Rank emblems as y-axis markers.
- Winrate gauge: 240° arc, `strokeWidth 10`, butt caps, wins arc `#a6b0f2`, losses arc `#f7665e`; center `text-lg font-extrabold` "60%" + `text-[10px] uppercase text-muted-foreground` "winrate" + "18W – 12L" (W `text-primary`, L `text-[#f7665e]`).
- Score ring (per match): circle `strokeWidth 13`, round caps; color by score: low `#f03a38`, mid `#f59451`, high `#a1e4f9`, MVP `#ffd47d`.
- Tooltip: `bg-popover border-border rounded-md text-xs shadow-sm`.

## 13. Match row (profile)

```
relative flex h-[62px] items-center gap-3 overflow-hidden rounded-md pl-3 pr-2
bg-foreground/3 ring-1 ring-inset ring-foreground/8 backdrop-blur-md
shadow-[inset_0_1px_0_0_rgba(255,255,255,0.08)]
```
+ two absolute overlays: result tint (`bg-destructive/20` loss, `bg-blue-600/25` win, `bg-black-400/20` remake) and gloss `bg-linear-to-br from-white/4 via-transparent to-transparent`.
K/D/A: `text-bl font-bold` with deaths in `text-[#f7665e]`; "Bonne équipe" chip 9px `bg-chart-1/12 text-chart-1`.

## 14. Buttons (shadcn `Button` variants)

| Variant | Classes |
|---|---|
| Gold CTA (premium) | `h-8 rounded-md px-3 text-[13px] font-bold bg-gold text-black-800 hover:bg-gold/90` ; large: `h-10 px-4 text-bm font-extrabold uppercase` + optional sheen `::before` animated `--sheen` |
| Ghost (account) | `h-8 rounded-md px-2.5 text-[13px] font-semibold bg-foreground/6 hover:bg-foreground/9 data-[state=open]:bg-foreground/9` + `ChevronDown size-3.5 opacity-40` |
| Primary | `bg-primary text-primary-foreground hover:bg-primary/90 rounded-md` |
| Outline small | `h-7 rounded-md border border-white/10 bg-black-600 px-2 text-xs font-semibold hover:bg-black-500` |
| Icon | `size-8 rounded-md border border-white/10 bg-black-600 text-black-200 hover:text-white` |

## 15. Footer

```
<footer class="bg-black-800">
  <div class="h-px w-full bg-linear-to-r from-transparent via-white/12 to-transparent" />
  <div class="mx-auto max-w-5xl px-4 pt-12 grid grid-cols-2 md:grid-cols-4 gap-10">   (one column per link group, 4 groups)
    column title: text-[10px] leading-[14px] font-bold uppercase tracking-wide text-muted-foreground
    links:        text-xs font-medium text-foreground/80 hover:text-foreground
  </div>
  <div class="mx-auto max-w-5xl px-4 py-3.5 text-[10px] text-muted-foreground">legal line</div>
</footer>
```

## 16. Radix state & focus cheat-sheet

| Component | Attribute | Style |
|---|---|---|
| Tabs trigger | `data-[state=active]` + `aria-selected:` | underline: `text-white border-b-blue-300`; pill: `bg-black-800/60 text-white` |
| ToggleGroup item | `data-[state=on]` + `aria-checked:` | `bg-primary text-primary-foreground` |
| Switch | `data-[state=checked]` | track `bg-primary`; thumb movement: keep the component's (§7) |
| Select / Dropdown trigger | `data-[state=open]` | `bg-secondary` (#363a3d) |
| NavigationMenu trigger | `data-[state=open]` | `bg-muted/50`, chevron `rotate-180` |
| Menu / Select item | `data-[highlighted]` | `bg-purple-200/10 text-white` |
| Command item | `data-[selected=true]` | `bg-purple-200/10` |
| Tooltip / Popover | `data-[state=delayed-open]`, `open`/`closed` | `animate-in fade-in-0 zoom-in-95` / `animate-out fade-out-0` |
| Focus (all controls) | `focus-visible` | `outline-none ring-2 ring-primary/60 ring-offset-2 ring-offset-background` (inputs: `border-primary ring-1 ring-primary/50`) |
| Hover rows / tiles | `hover` | `bg-purple-200/5` (tiles up to `/15`), 150–200ms |
| Disabled | `disabled` | `opacity-50 pointer-events-none` |
