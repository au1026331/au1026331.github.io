# AGENTS.md

Three pure HTML/CSS/JS children's games. No build step — open any `.html` file directly in a browser.

## Commands

| Action | Command |
|--------|---------|
| Start dev server | `npm start` |
| Open a game | Open `index.html` in browser (or `npx serve .`) |

## Games

| File | Game | Mechanic |
|------|------|----------|
| `index.html` | 遊戲樂園 (launcher) | Links to all 3 games |
| `memory.html` | 動物記憶配對 | Flip cards, match 8 pairs |
| `whack.html` | 打地鼠 | Click moles, 30s timer |
| `catch.html` | 接水果 | Move basket with mouse/touch/keyboard, catch falling fruit |

## Conventions

- All games are **single HTML files** — self-contained, no frameworks, no dependencies
- Uses emoji for graphics (no image assets needed)
- Touch- and mobile-friendly (viewport meta, touch events, responsive layout)
- Game logic is inline `<script>`, styles are inline `<style>`
- To add a new game: create a single `.html` file, then add a link card in `index.html`
- Landscape-heavy games (catch) use `canvas`; others use DOM manipulation
- Each game has a back button linking to `index.html`
