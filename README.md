# A Web of Relations — Third Edition (The Drift Edition)

Kevin Flinn · edited, rewoven and expanded by Mark Downham · Principia Humanitatis · December 2026

Live: https://markdownham88-crypto.github.io/web-of-relations/

Two self-contained editions, `index.html` (the Third Edition, ~24 MB) and `atomic.html` (the Atomic Edition, ~18 MB), with the two earlier codex files `codex-2026.html` (the 2026 codex as published) and `Index.html` (the earlier alternate codex). **Read `editions.html` for how they fit together.** It needs no build, server or external assets beyond optional Google Fonts.

## What is in it
- **The 2026 codex, entire**: 831,660 words in 374 parts, carried verbatim, with its Atlas, Apparatus, Architecture, Oracle search, Focus/Flow reader and Living Map.
- **Three restored parts**: the Spine, the Schön part and the Stacey part, which had survived only in `Index.html`.
- **Five new Books**, in the *Entering the Drift* style:
  - VII · Powsels & Thrums (Flinn, *Organisational Development in Practice*, 2025)
  - VIII · The Second Reading (anthro-complexity after November)
  - IX · The Drift Entered
  - X · Heartburst in the Web
  - XI · The Library
  - XII · The Workbench
  - XIII · Heartburst Ignition (experimental: creativity as thermo-nuclear kenosis, six instruments and a bisociation engine)
- **45 kinetic interactive figures.** Each one can be turned over for its explainer, demonstrated with “show me”, opened full-screen in a gallery that stays live, saved as an image, and played with sound. They include **The Living Web**, a map of the whole edition drawn from its own cross-references (440 parts, 1,679 threads).
- **The Library**: *Entering the Drift*, *Humans Are Not Estuaries*, *The Compass and the Loom*, *Rough-Hew Them How We Will* and *Heartburst* and *To the Strait-Jacketed, the Other Always Seems Baggy · Redux* are carried in full in the page with all their images and diagrams. Each is also stored as a byte-identical compressed original that opens in a live reader. A single search covers all six.
- **A preservation certificate**, computed at build time, checks that every text unit of every source is present.

`Index.html` is the earlier alternate file, kept under the Additive Covenant. Its unique content is now inside `index.html`.

## The Atomic Edition (`atomic.html`)
Everything, in one file, taken back to its atoms: the whole 2026 codex (with the three parts restored from `Index.html`), the Third Edition's own Books (Overture, VII–XII, Coda, with the lexicon written out) and the five Library treatises in full (*Entering the Drift*, *Humans Are Not Estuaries*, *The Compass and the Loom*, *Rough-Hew Them How We Will*, *Heartburst*): **27,907 atoms in 941 parts and 22 Books** (Book XIII and the Redux included). Every atom is carried word for word inside its own ancestors' tags, so each text keeps its own stylesheet, colour codes and layout; all images and the codex's 12 live instruments are kept and run.
- **Easy to read**: ☰ Contents (every Book and part, searchable), Aa Reading (text size, line width, one continuous page or separate atoms, paper tone, line spacing, motion), previous/next part at the foot of every part, "continue where you stopped", and ↩ back after any jump.
- **Every link lands**: cross-references, Library links, glossary terms and route links all resolve to their atom, even in parts not yet drawn, in other treatises, or in the codex.
- **Eight views**: Cover (with the full reading guide), Flow, Constellation, Spectrum, Threads, Dérive, Loom (your own exportable arrangement) and Studio (concordance, compare, lexicon, highlights & notes, read aloud, progress, oracle, statistics).
- **1,138 interactive figures**: 1,081 generated from the text of their own parts (eighteen kinds) and the 57 Third-Edition instruments in their own chambers; any figure can be inserted after any atom.
- The build refuses to finish if any text unit, id, inline style or image of any source is missing.

## In both editions (December 2026)
- **Freeze**: ❚❚ at the left edge (or Shift + F) stops every animation on its current frame; ⏭ steps one frame; ▶ continues.
- **Enlarge**: every picture, diagram, figure and instrument opens large and still working (⤢ when you point at it); zoom, move, save a picture; Esc puts it back.
- **Legible figures**: halos behind every word drawn in a figure; larger figure titles.
- **Retractable panels**: every side panel folds away to a tab at the screen edge; on wide screens the open contents rail moves the text aside.
- **The Loom in both editions**: gather anything, weave a cloth on a word, arrange, weave map, present full screen, undo/redo, export/import, and a self-playing demonstration.
- **Steady scrolling**: no fading, sliding or pulsing text; figures reserve their height before they wake, so the page does not jump.

## Deploy
Commit `index.html`, `atomic.html`, `codex-2026.html`, `Index.html`, `editions.html`, `.nojekyll` and this README to the default branch. GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root) serves `index.html` at the site address.
