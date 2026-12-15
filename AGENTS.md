# AGENTS.md

## Repo shape

Documentation collection only. No code, build, test, lint, or typecheck commands.

Top-level directories each hold a provider's saved API docs:
- `Docs7/` — Mintlify-style docs (`docs.json`, `index.mdx`, `docs7-api.md`)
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
- Browse entry point is `Docs7/index.mdx`, served styled by the Docs7 renderer (`docs7 dev`), which routes `.md`/`.mdx` pages only (`index`, `docs7-api` in `docs.json`). The converted `.html` static portals were replaced by the `.md` source pages restored from `Docs Backup/`; do not point `docs.json` navigation at `.html` files.
