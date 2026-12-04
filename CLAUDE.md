# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file static habit tracker (`index.html`) themed around December 2026. No build step, no dependencies, no package manager — open the file directly in a browser.

```bash
open index.html
```

Deployed on GitHub Pages at `https://veronikazavgorodnia47.github.io/advent-habits/`.

## Assets

`Assets/` holds SVG/PNG illustrations used in the collection unlock feature:

- `Clothes/` — Hat, Gloves, Socks
- `Decor/` — ball, heart, star
- `Ginger/` — boy, girl, happy
- `Toys/` — Bricks, Horse, Train
- `Treats/` — cookie, Cookie Tree, hot_chocolate
- `Gifts.svg` — header illustration
- `Pattern.svg` — repeating background texture
- `preview.png` — 1200×630 OG social preview image

## Architecture

Everything lives in `index.html` in three sections: `<style>`, HTML shell, `<script>`.

### State

One object `S = { habits[], done{}, goal }` persisted to `localStorage` under key `hb26`. `habits` is always exactly 7 entries. `done` keys are `"hi-d"` strings (e.g. `"0-3"` = habit 0, day 3).

### Layout

Split-table pattern: `.col-fixed` (240px, `position` sticky via flex) holds habit names; `.col-scroll` (flex: 1, `overflow-x: auto`) holds the 31 day columns. Both are built from separate `<table>` elements whose row heights are manually synced by `syncHeights()` after build and on `resize`.

### Key functions

| Function | What it does |
|---|---|
| `buildTable()` | Full render of both tables from `S`; call after state load |
| `syncHeights()` | Equalises row heights between the two sibling tables |
| `toggle(hi, d)` | Flips `S.done["hi-d"]`, patches DOM dot directly — no full re-render |
| `renderProg(hi)` | Updates the progress bar in the scrollable table for one habit |
| `renderMeta(hi)` | Updates count + streak under the habit name in the fixed column |
| `streakHabit(hi)` | Returns current consecutive-day streak ending at TODAY |
| `updateStats()` | Recomputes the four stat tiles; calls `renderMeta` for all habits, `updateCollections`, `updateNextUnlockCard` |
| `buildCollections()` | Renders the 15 collection cards from `ALL_ITEMS` |
| `updateCollections(total)` | Locks/unlocks cards based on `Math.floor(total/10)`; fires modal + confetti on new unlock |
| `updateNextUnlockCard(total)` | Updates the progress bar card showing distance to next unlock |
| `launchConfetti(big)` | Canvas-based confetti burst; `big=true` on full collection complete |
| `showUnlockModal(item, allDone)` | Shows the unlock modal on new unlock (earn message) |
| `showGiftModal(item)` | Shows the same modal when clicking an already-unlocked card (view message) |

### Init order (critical)

```js
buildTable();
buildCollections();           // must come before updateStats
_prevUnlocked = Math.floor(Object.keys(S.done).length / 10);  // seed before updateStats to suppress modal on load
updateStats();
```

`buildCollections()` must run before `updateStats()` because `updateCollections()` (called inside `updateStats`) needs the card DOM elements to already exist. `_prevUnlocked` must be seeded before `updateStats()` to prevent the unlock modal firing for already-unlocked items on page load.

### Day editability rules

- `d > TODAY` → class `locked`, `pointer-events: none`
- `d === TODAY - 1` → class `yesterday-col`, dashed gold border, fully clickable
- `d === TODAY` → class `today-col`, gold header + tinted background
- All earlier days are also clickable

### Collections unlock sequence

`ALL_ITEMS` is a flat array of all 15 items in order (Treats → Clothes → Decor → Ginger → Toys, 3 each). Item at index `i` unlocks when total check-ins `>= (i+1) * 10`. The next-unlock card shows a 0–10 candy-stripe progress bar for the current batch of 10.

### Key design decisions

- `TODAY` = `new Date().getDate()` — no hardcoding; days unlock automatically as December progresses
- Confetti is a self-contained IIFE using a `<canvas id="confetti-canvas">` fixed over the page; it clears itself when all particles fade
- The habit name input truncates with `text-overflow: ellipsis` at rest and expands on focus
- `goal` is kept in `S` but the UI field was removed; the key remains in localStorage for forward compatibility
- DOM elements retrieved with `getElementById` are cast via JSDoc (`/** @type {HTMLElement} */`) for type safety — do not remove these casts
- Default habits only apply to first-time visitors; returning users keep their `localStorage` state
