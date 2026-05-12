# LML Talk

Reveal.js slide deck for the WXYC Library Metadata Lookup (LML) lightning talk. Six minutes; eight slides; D3.js visualizations inline.

Companion to [`freeform-map-talk`](https://github.com/WXYC/freeform-map-talk) — same stack, same theme, different subject.

## Presenting

The deck is a single static HTML file with no build step. Serve it with anything:

```bash
python -m http.server 8080
# Open http://localhost:8080
```

Or just open `index.html` in a browser. There's no live demo iframe in this deck, so file:// works fine.

## Files

- `index.html` — Reveal.js slide deck with inline D3.js graphics
- `talk-outline.md` — Speaker-facing outline with timing
- `speakers-notes.md` — Full speaker notes plus hidden material to share if asked

## Slide map

| # | Title | Visualization |
|---|---|---|
| 1 | Let's Talk About Metadata | text |
| 2 | A song hits the air | flowsheet card (FKA Twigs) → LML hub → six metadata slots |
| 3 | Six surfaces, one source | LML at center; direct consumers + Backend-Service intermediary; discogs-etl upstream |
| 4 | The library has quirks | 4-tile mosaic of real malformed entries |
| 5 | Try, then fall back | the four-strategy search cascade |
| 6 | Many names for the same artist | identity hub & spoke (Hailu Mergia → 6 services) |
| 7 | What LML helped us find | catalog stacked-bar + "3,490" hero + "WXYC EXCLUSIVE" badge |
| 8 | Connective tissue | text |

## Slide navigation

- Arrow keys advance/retreat slides and fragments
- `f` for fullscreen, `s` for speaker view, `Esc` for the slide overview

## Editing

All D3 rendering functions live in the `<script>` block at the bottom of `index.html`, keyed by slide id (`renderLifecycle`, `renderQuirks`, `renderDiacritics`, `renderCascade`, `renderIdentity`, `renderDownstream`). Each is independent — edit one without touching the others.

Color tokens live in the `CONFIG.colors` object at the top of the script.

Slide content (HTML + fragment markers) is in the `<section>` blocks inside `<div class="slides">`.
