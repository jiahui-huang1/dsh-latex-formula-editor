# DSH LaTeX Formula Editor

English · [简体中文](README.md)

[![npm](https://img.shields.io/npm/v/dsh-latex-formula-editor.svg)](https://www.npmjs.com/package/dsh-latex-formula-editor)
[![topic](https://img.shields.io/badge/topic-dsh--plugin-0e7490.svg)](https://github.com/topics/dsh-plugin)

A free, open-source and fully offline LaTeX formula editor that lives in the **left sidebar** of the DeepSeek Harness Web UI (icon `Σ`).
Interaction follows [latexlive.com](https://www.latexlive.com/), but everything runs on your own machine: maths is rendered by the
bundled MathJax, PDFs are parsed by the bundled PDF.js — no account, no quota, no uploads (except the recognition backend you configure).

- Sidebar entry → one panel with five views: **Editor / Image OCR / Document OCR / Favourites / Help**
- Live LaTeX rendering (MathJax 3.2.2, SVG output, offline)
- UI scale **125%** by default (Settings → UI scale, 100%–200%)
- Light / dark theme switch (follows the system by default), 简体中文 / 繁體中文 / English
- Copy the formula as an image (the background follows the preview surface: white / dark / transparent), or export a self-contained HTML page that opens offline
- Export bar with five groups: copy image / images / code / documents / escaping
- Drop a `.tex` / `.txt` file straight onto the editor to import it

![Editor](docs/img/editor.png)

## Features

### Quick tools

Ten tiles above the input: **common symbols / Greek / fractions & calculus / roots & scripts / limits & logs / trigonometry /
integrals / large operators / brackets & floors / matrices**.

- Each tile icon is a live-typeset representative formula, not an image
- Hovering a tile expands its symbol panel **4px below**, grouped exactly like the palette data (e.g. Greek → lower case 30 / upper case 11); it collapses when the pointer leaves
- Every symbol has a ☆ in its corner to save it to favourites; clicking the symbol inserts it at the caret
- The tile strip scrolls horizontally with the mouse wheel (vertical wheel is translated), so the right-most tiles are reachable

![Quick tools](docs/img/hover.png)

### Templates

Ten template tiles: **algebra / geometry / inequalities / integrals / matrices / trigonometry / statistics / sequences /
physics / chemistry** — hover to expand and insert a ready-made snippet (quadratic roots, law of cosines, AM-GM,
binomial theorem, variance, geometric series, Schrödinger equation, chemical equations …).

![Templates](docs/img/templates.png)

### Format row

A separate row below the tiles, divided by a rule, with eight equal 62px icon buttons:

| Button | What it does |
| --- | --- |
| Colour | Palette icon + colour picker; picking a colour wraps the selection in `\textcolor{#hex}{…}` |
| Font | Roman / bold / italic / underline / sans / blackboard / calligraphic / fraktur, each rendered in that font inside the menu |
| Size | Nine steps from tiny to huge, each rendered at that size inside the menu |
| Environment | align / aligned / gathered / cases / split / array / eqnarray, plus "none" (strips the outer environment); wraps the selection in `\begin{…}…\end{…}` |
| Clear | Empties the source |
| Undo | Undo the previous edit (keystrokes within 400 ms merge, up to 120 steps) |
| Redo | Redo an undone edit (`Ctrl/Cmd+Shift+Z`); typing again clears the redo history |
| Import | Reads `.tex` / `.txt`; you can also drop the file onto the editor |
| Favourite | Saves the current formula to favourites |

With a selection the text is wrapped; without one an empty shell is inserted and the caret placed inside.

Drag-and-drop accepts only `.tex` / `.txt` (or `text/plain`); other types show a notice and leave the source untouched. The encoding is detected automatically: UTF-8 (with or without BOM), UTF-16 (BOM) and GBK/GB18030 all import correctly, so Chinese comments no longer turn into mojibake. A whole paper is reduced to its body: the `\documentclass` / `\usepackage` preamble, the `\begin{document}…\end{document}` wrapper and layout-only commands such as `\section`, `\label`, `\cite` or `\includegraphics` are stripped, so the preview no longer fails with `Unknown environment 'document'`.

Documents over 20,000 characters switch to plain-text mode: per-keystroke highlighting and automatic typesetting pause (they would freeze the panel), and the preview offers a **Render all (may be slow)** button instead. Export and copy always use the full source. If one automatic typeset takes longer than 800 ms — normal above roughly 10–20k characters — later edits enter the same paused mode with an "Auto preview paused" chip in the toolbar; render manually when you need to. Dropping below 12,000 characters restores per-keystroke preview.

`Ctrl/Cmd+V` with a screenshot in the editor recognises it and inserts the LaTeX at the caret (progress shows in the toolbar; on failure retry or use the Image OCR tab). Plain-text and rich-text pastes are untouched.

When the local storage quota is full — long formulas plus history snapshots can fill it — saving first trims the "Recent formulas" history and retries; if it still does not fit, the panel says so instead of silently dropping the edit. Export important formulas as a backup.

### Favourites

The fifth tab; every favourite is a card:

- **Title** (the tile name when favourited from a tile, otherwise the first 24 characters of the formula, falling back to "Untitled formula"; click to rename), **timestamp**, **rendered preview**, **LaTeX source** (click to copy)
- **Insert / Copy / Delete** buttons
- A search box filters by **title or source**
- The cap defaults to **10** (Settings → Favourites limit, 1–50); beyond it the oldest entry is removed and a warning toast says so

![Favourites](docs/img/favourites.png)

### Output

The export bar sits at the top of the preview column, with five controls:

| Menu | Options |
| --- | --- |
| Copy image | Puts the formula on the clipboard as PNG, ready to paste into Word / PowerPoint / chat; the background follows the preview surface (white / dark / transparent) |
| Image | SVG / PNG / JPG (3× scale) |
| Code | LaTeX, AsciiMath, Typst, SVG Code, HTML inline, HTML display, MathML (submenu: MathML / mml: / m: / attr:), OMML |
| Document | Word (.docx), LaTeX (.tex), Markdown (.md), HTML (.html) |
| Escape | Escaped backslash, `$…$`, `$$…$$`, `\(…\)`, `\[…\]`, JSON string |

`HTML (.html)` writes a single offline file: the formula is inlined as vector SVG, with the LaTeX source folded underneath and no scripts or external assets — recipients can double-click it in any browser, even without DSH or this plugin.

AsciiMath and Typst are produced by a real TeX parser and OMML by converting the MathML DOM into Word's formula structure — not by copying the LaTeX source.

- Multi-line environments (`align` / `aligned` / `gather` / `split`) become Typst alignment `&` points and `\` line breaks that compile as-is; AsciiMath has no alignment syntax, so rows are joined with ` ; ` and unsupported environments are flagged
- The code menu nests the four MathML prefixes (plain, `mml:`, `m:`, `attr:`) in a submenu; all four are valid XML

- Structured formulas: fractions, superscripts/subscripts, roots (including `\sqrt[n]{}`), integral/sum limits and matrices are written as real OMML, so they stay editable in Word; `pmatrix` / `bmatrix` / `vmatrix` / `matrix` become a native Word matrix with the matching delimiters
- Multi-line environments: `align` / `gather` / `aligned` / `cases` become real multi-line Word formulas (the MathJax equation-number column is dropped), never a single line of raw LaTeX
- "Copy image" uses the browser clipboard API, so the first use may ask for permission; a denial shows a message instead of failing silently
- The copied PNG background follows the preview surface: white gives an opaque white PNG, dark gives a dark PNG (good for dark slides / chats), transparent stays transparent
- Markdown export always wraps the formula in a single `$$ … $$`; when the source already carries `$…$` / `$$…$$` / `\[…\]`, the outer delimiters are stripped first, so nothing nests
- Formula numbering: when enabled, a multi-line environment (`align` / `gather`, …) gets exactly one number for the whole block and `\tag{…}` is kept as written; when disabled no automatic number appears at all
- Matrices, `cases` and `aligned` map to Typst constructs (`mat(...)`, `cases(...)`, `&` alignment), and font commands such as `\mathbb` / `\mathcal` / `\mathfrak` become `bb()` / `cal()` / `frak()`; relations and set operators use their real Typst names (`\neq`→`eq.not`, `\subset`→`subset`, `\setminus`→`without`, `\cap`→`inter`, `\ddot`→`dot.double(...)`), and anything unrecognised falls back to quoted, upright text instead of an invalid identifier; the Typst output is compiled against typst 0.15.1 for every built-in symbol (109 items) and a 74-formula corpus
- AsciiMath has limited expressive power: alignment environments such as `aligned` / `gather` are joined row by row with ` ; `, `cases` emits the `{:(value, condition),(value, condition):}` piecewise form, and `\substack` / `\boxed` / `\tag` keep only their content; anything not fully converted shows the "not fully converted" notice so you can decide whether to adjust it

The canvas background follows the theme: white in the light theme, black in the dark theme (transparent / white / dark can still be picked manually).

### Recognition

- **Image OCR**: drop, paste or pick an image; the configured model returns LaTeX and inserts it. Every result is also kept in "Recent results" (last 10, surviving reloads, tab switches and panel switches), where you can load it back, copy it, send it to the editor, delete one entry or clear the list. Recognition keeps running when you switch panels or conversations and the result shows up when you come back; pressing "Cancel" keeps the previous result, and a failure shows the reason with "Retry / Open settings"
- **Document OCR**: renders each PDF page and recognises it page by page; when done you can **download Word (.docx) / LaTeX / Markdown** — the Word file contains real Office Math (Cambria Math) equations, with fractions, roots, scripts and matrices preserved and editable in Word. Switching tabs does not interrupt a run; pressing "Cancel" keeps the finished pages and the button becomes "Continue recognition (N pages)" to run only the remaining ones (finished pages are not re-run or billed again); once all selected pages are done it reads "All selected pages recognized". Records are kept forever by default (a retention period can be set in Settings, and the list can be cleared by hand). Each record can also be **viewed** (read-only page-by-page dialog) or **sent straight to the editor**, without downloading or re-running recognition, and a "Send all to editor" button at the bottom sends every page recognized in this run joined together (replacing by default, appending at the end when "Replace editor content after recognition" is off)

![Document OCR](docs/img/doc-ocr.png)

### Interface

- **125%** scale by default, adjustable 100%–200%; narrow panels switch to a compact layout (tabs wrap, actions become icons, panels scroll internally)
- Light / dark slider (sun / moon icons), system default
- Language menu: 简体中文 / 繁體中文 / English (traditional Chinese is derived from the simplified dictionary on the fly)

![Settings](docs/img/settings.png)

## Install

The plugin is normally mounted from a **local directory** (`link:` dependency), and it is also available on npm:

```bash
# local directory
git clone https://github.com/jiahui-huang1/dsh-latex-formula-editor.git
pnpm dsh plugin add ./dsh-latex-formula-editor

# or from npm
pnpm dsh plugin add dsh-latex-formula-editor
```

Then enable **LaTeX Formula Editor** in the DSH sidebar (entry id `latex-editor`). Restart DSH after changing the plugin.

## Layout

```
index.js                Host half: static asset routes, recognition endpoint, settings persistence, latex_formula tool
client.js               Client entry: registers the sidebar entry (sidebar.panellist) and the main panel (main)
lib/
 ├─ 00-core.js           namespace, i18n, settings store, UI primitives, icons
 ├─ 10-latex.js          symbol palette / templates / parser / source utilities
 ├─ 20-render.js         MathJax rendering, image/code/document exports, PDF writer
 ├─ 30-visual.js         legacy symbol / template panels and structure tree
 ├─ 35-tiles.js          quick-tool and template tiles, favourites
 ├─ 40-recognition.js    recognition backends (harness model / OpenAI-compatible endpoint)
 ├─ 45-convert.js        TeX → AsciiMath / Typst, MathML → OMML
 ├─ 50-app.js            main UI: editor, preview, export, history
 ├─ 56-recognition-panels.js  image and document OCR panels
 ├─ 60-settings-help.js  settings and help page
 └─ 90-skin.js           corporate-clean skin and theme tokens
vendor/                 MathJax 3.2.2 and PDF.js (shipped with the plugin)
```

## Settings

- **Editor**: UI scale (125% default), source font size, word wrap, formula numbering (one number per multi-line block), favourites limit
- **Recognition**: `auto` prefers the harness model; otherwise fill in an OpenAI-compatible endpoint (URL / model / key)
- Rendering and export are fully offline; only OCR sends the image to your backend
- Settings live in `<DSH_HOME>/latex-editor/settings.json`; the endpoint key is written there too (plain text), so leave it empty on shared machines

## Requirements

- DSH ≥ 1.0 (Cordis plugin spec: `dsh.bundle.patch` + `dsh.client`)
- No build step on the browser side; MathJax and PDF.js ship with the plugin

## Licence

MIT
