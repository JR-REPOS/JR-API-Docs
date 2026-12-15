# AGENTS.md

## Repo shape

Documentation collection only. No code, build, test, lint, or typecheck commands.

Top-level directories each hold a provider's saved API docs:
- `Docs7/` — Mintlify-style docs (`docs.json`, `index.mdx`)
- `DragSelect/` — API docs + raw JSON scrapes under `DragSelect Raw/`
- `GoogleGemini/` — Gemini API docs (markdown under `gemini.api.docs.english/`) plus sitemap
- `Puter.com/` — Puter tutorials/encyclopedia (markdown) plus sitemaps; raw HTML under `tutorial.puter.api.docs.files/`

## Conventions

- Preserve existing file formats and directory layout; do not reorganize scraped content.
- `README.md` is a one-line title (`# API-Docs`); keep it minimal.
- `Docs7/docs.json` is the only structured config (Mintlify navigation); edit carefully and keep valid JSON.

## Gotchas

- Many filenames contain spaces and mixed casing; quote paths in shell commands.
- `DragSelect Raw/*.json` are raw scraped snapshots — treat as data, not source to refactor.
- Browse entry points are the styled `index.html` files (repo root + `Docs7/index.html`); serve either tree with any static server or open via `file://`. `Docs7/index.mdx` stays MDX for the Docs7 renderer, which only routes `.md`/`.mdx` pages (`index`, `docs7-api` in `docs.json`) and 404s `.html` files — do not point `docs.json` navigation at converted `.html` docs.
