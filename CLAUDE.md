# Krea Notes Hub: notes for Claude

## What this is
A single-page web app for Krea University students to share and study notes. The whole site is `index.html` (readable source). `index.min.html` is the minified build that gets published.

## How it runs
It runs as a Claude artifact. Platform features come from `window.claude.use(name)`:
- `db`: shared data. Each student writes only their own document `u/<id>`; moderators write `mod/state`, `mod/topics`; emails live in `apps/<id>` (moderators only); private progress, plans, saved notes and study copies live in `data/users/<id>/`.
- `user`, `assets`, `sample` (AI), `tts`, `dictation`, `mcp` (Google Drive).

## Conventions
- Plain HTML, CSS and JavaScript in one file. No build step except minifying.
- Everything from other users is escaped with `esc()` before it goes into HTML.
- Views are functions named `vSomething()` that return HTML strings; `render()` picks one by the URL hash.
- Heavy libraries (pdf.js, mammoth, JSZip, SheetJS, Mermaid, KaTeX) load only when needed through `loadLib()`.
- Notes that users read go inside `.protect` (watermark, no copy or right-click).

## Making a change
1. Edit `index.html`.
2. Check the script: `node --check` on the extracted `<script>` block.
3. Build: `npx html-minifier-terser --collapse-whitespace --conservative-collapse --remove-comments --minify-css true --minify-js true -o index.min.html index.html`
4. Publish `index.min.html` to the artifact, then commit both files.

## Product rules
- Students' own notes come first; the site is a backup (see the "Your own notes come first" page).
- Coins are points only. No real money in this version.
- Do not invent course, faculty or personal details. Take them from Krea's website or the developers.
