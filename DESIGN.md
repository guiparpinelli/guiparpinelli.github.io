# Design System — parpi(1)

## Visual World

**The man page** — a read-only Unix manual entry (`PARPI(1)`) rendered directly in the browser. Deep cool slate-night ground, monospaced typography throughout, bold uppercase section heads, indented body lines, and a single lime accent reserved exclusively for the clickable contact link. No window chrome, no CRT effects, no phosphor glow, no cards, and no decorative ornament.

## Color Tokens

| Token | Value | Role |
|---|---|---|
| `--bg` | `#1a1b26` | Page ground (slate night) |
| `--ink` | `#c0caf5` | Primary body copy (periwinkle) |
| `--ink-strong` | `#eef0f3` | Section headings (`NAME`, `DESCRIPTION`, `AUTHOR`) |
| `--ink-muted` | `#7f86a8` | Top manual header (`PARPI(1)`, `User Commands`) and bottom pager footer (≥4.5:1 on `--bg`) |
| `--accent` | `#9ece6a` | Reserved strictly for the contact link (`me@parpi.dev`), its reverse-video hover fill, focus ring, and text selection |

## Typography

- **Face:** `'Fira Code'` (self-hosted variable woff2 in `./fonts/fira-code-400.woff2`, weight range `300 700`), falling back to `ui-monospace, 'SFMono-Regular', Menlo, Monaco, Consolas, monospace`.
- **Scale:**
  - Body (`--type-size`): `clamp(1rem, 2.8vw, 2.5rem)`, weight `400`, line-height `1.32`, measure `max-width: 72ch`.
  - Section heads (`--head-size`): `clamp(1.25rem, 2.9vw, 2.6rem)`, weight `700`, uppercase, tracking `0.02em`.
  - Numerals: `font-variant-numeric: tabular-nums`.

## Layout & Spacing

- Full-viewport vertical flex column (`min-height: 100svh`), horizontal padding `--gutter-x: clamp(1.125rem, 1.4vw, 1.5rem)`, vertical padding `--gutter-y: clamp(1rem, 2.1vh, 1.5rem)`.
- Top bar (`header.man-header`): 3-column horizontal spread (`PARPI(1)` / `User Commands` / `PARPI(1)`); right duplicate hides below `640px`.
- Body (`main.man-body`): stacked `<section>` blocks with body paragraphs indented by `--indent: clamp(1.25rem, 9.3vw, 8.2rem)` (`1.25rem` on mobile `≤640px`).
- Footer (`footer.man-footer`): anchored to bottom edge in `--ink-muted`.

## Interactive & Browser Surfaces

- **Contact link (`.contact-link`):** underlined `#9ece6a` (`2px`, offset `0.16em`). Hover flips to terminal reverse-video (`background: #9ece6a; color: #1a1b26`). Keyboard `:focus-visible` shows a `2px solid #9ece6a` outline with `4px` offset.
- **Selection:** `::selection` uses `#9ece6a` background with `#1a1b26` ink.
- **Motion:** 140ms ease-out color/background transition on the link only; disabled under `prefers-reduced-motion: reduce`.
