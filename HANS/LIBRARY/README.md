# 🔍 Hans' Archives — The Magnified Library

A deep-purple vampire library game, finished from the original
`cafedreamr.art/HANS/LIBRARY` “Magnified Judge” shelving test. Static files
only — no build step. Open `index.html`, or drop the folder on any host.

```
hans-library/
├── index.html                  ← the whole game
├── README.md                   ← this file
└── images/
    └── hans-hologram.jpeg      ← the Official Hans hologram portrait
```

## The opening

A bluish-deep-purple monocle on a wand hovers over the words **Hans Archives**.
Everything is blurry at first; the monocle drifts and wobbles, hunting focus —
first on “Hans”, then on “Archives” — until both words snap clear and the
loader opens *through the lens* into the library (about 6 seconds; click
anywhere, or “enter the stacks →”, to skip). **🔍 Monocle again** replays it.

## How to play

Shelve every carrier book on its proper shelf — **drag**, or **tap a book then
tap its shelf** (keyboard works too). Wrong shelf? Hans' eyebrow rises, his
line **glows**, the carrier politely ducks out of the way with his words in a
toast above it, and exactly **one** soft techie beep nudges your attention.
After each shelving, a gold **▼ next shelf** anchor marks the next book's home
(scrolling gently there only if it's off-screen).

1. **Wave 1 (6 books)** — Othello, The Tempest, Middlemarch, Frankenstein,
   City of God, Meditations.
2. Shelve all six and **Tea & Order** unlocks; *On the Origin of Species* and
   Hans' own *Earl Grey & the Pinkie Question* arrive.
3. Tea restored, the carrier rolls again with the **siblings' books**:
   Star's *A Squirrel Field Guide*, Pearl's *The Night I Left Obsidian*,
   Milo's *Reading Rain in the Tea Garden*, Charis' *Breathing, Measured in
   White Rats* — and Chari's documentary *Behind the Glass: Watching Miki
   Watch*, shelved on the newly opened **Codes & Watching — Miki's Corner**.
   (Miki's own data stays private. She reviewed the film: three redactions.)
4. All **13** shelved and Hans awards you his **bookmark** — a layered 3D
   monocle-medallion-and-teacup reward that tilts in the light as you hover.
   Flawless runs earn the gold *Pinkie-Perfect* tier.

## Hans, two ways

The hologram panel (and balcony avatar) shows the official portrait
`images/hans-hologram.jpeg` by default, with a **✒️ Vector Hans** toggle for
the built-in SVG version beside it. Swap the JPEG for a future video poster
frame any time — the speech bubble above the toggle mirrors his balcony lines.

## Daylight twin

**☀️ Daylight** flips the whole page — loader included — into the aged-cream,
coffee-stained Cafedreamr palette of the sister quest, and remembers the
choice. The library links downstairs to **Dreamr Quest**
(`cafedreamr.art/GRID/`): Hans teaches etiquette there, pinkie question and all.

## Run it locally

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Opening `index.html` directly from disk also works. Sound is synthesised live
with WebAudio (glass chimes, book thocks, one hologram beep per Hans line) —
no audio files; the balcony Sound button mutes it.

## Publish on GitHub Pages

1. Add the `hans-library/` contents to your repo — under **`HANS/LIBRARY/`** to
   mirror `cafedreamr.art/HANS/LIBRARY/` (keep `images/` beside `index.html`).
2. Push, then **Settings → Pages** → your branch.
3. Visit `https://<username>.github.io/<repo>/HANS/LIBRARY/`.

## Customise

Everything game-facing is in `index.html`:

- **Shelves & books** — `SHELVES` and `BOOKS` objects (titles, authors, correct
  shelves, colours, Hans' praise/hint lines). New wave book = one entry in
  `BOOKS` + its id in a wave list.
- **Hans' dialogue** — `PERSONALITY_MISTAKES`, `INITIAL_LINE`, per-book
  `praise`/`hint`; `setDialogue()` is the single doorway every line passes
  through (glow, toast, carrier-duck and beep all hang off it).
- **The loader** — `renderLoader(t)`: Hans phase 0–2400ms, Archives
  2400–4700ms, settling to 5600ms, opening by 6400ms. The monocle is inline
  SVG; the sharp-in-lens effect is a masked title layer tracking its centre.
  `window.__hansLoader.seek(ms)` freezes a moment for screenshots;
  `.skip()` opens the library.
- **The bookmark** — `#rewardBookmark` markup + `.bookmark-*` CSS; tiers are
  assigned in `completeGame()` from the mistake count.
- **Daylight** — `body.daylight …` CSS overrides at the end of the style block;
  toggle logic in `applyTheme()`.
- **Links** — search `cafedreamr.art` (footer, completion banner; the Grid
  link is `…/GRID/index.html`).

## Notes & license

Balcony, shelf columns, carrier cart, judging hologram and Hans' temper are
carried over from the original unfinished page — finished, not replaced.
Book covers/spines are CSS; the vector Hans is inline SVG; the one photo
asset lives in `images/`.

No license file is bundled; add the one you prefer for your repo before
publishing if you want one.

*Hans is watching. Shelve carefully. 🫖*
