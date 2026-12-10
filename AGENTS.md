# AGENTS.md

## Overview and stack

Personal Stage 1 site (`https://syafiqkay.com`, public source) for Syafiq Kay across clinical pharmacy, mental health law, and technical work. LinkedIn owns the canonical career record; the local CV, labs, and `/admin/` are retired. Retired site-plan and roadmap notes are archived in `wiki:references/sk-com-retired-roadmap.md`.

- **Stack**: Python 3.13, Django 6, `uv`, Gunicorn, WhiteNoise, and `folio` (`>=0.2.0`, pinned in `uv.lock`).
- **Design assets**: `folio` supplies the Homepage and Reading templates, CSS, F3 IBM Plex fonts, and light and D1 dark tokens via Django app discovery. There is no repo-local CSS, font bundle, JavaScript build step, or `npm`.
- **Content**: Markdown files with YAML frontmatter in `content/notes/`, cached in memory. Restart Django after content edits.
- **Database**: In-memory SQLite (`:memory:`) only. Do not add application models, a persistent database, or secrets in code.

## Routes

- `/`: Stage 1 homepage.
- `/notes/<slug>/`: Published note or essay (`Reading` layout).
- `/cv/`, `/labs/`, `/about/`, `/writing/`, `/writings/`, `/notes/` (plus subpaths of the first five): Django HTTP `302` redirects to `/`.
- `/robots.txt`: Plain-text robots policy.

## Commands

Use `uv`, never bare `pip`. Production installs with `uv sync --frozen --no-dev` and runs commands with `uv run --frozen --no-dev`. Server startup and static export require `DJANGO_SECRET_KEY` (the standalone `check --deploy` command generates an ephemeral key when unset, so it cannot validate a real secret unless supplied). Set `DEBUG=True` and `ALLOWED_HOSTS=localhost,127.0.0.1` for local `runserver`.

Run `scripts/check` before every push; CI calls the same script (pytest, `check --deploy`, `export_static`, `check_static.py`).

```bash
uv sync --frozen
uv run python manage.py runserver
uv run pytest
uv run python manage.py check --deploy --fail-level WARNING
uv run python manage.py export_static
uv run python scripts/check_static.py
```

`scripts/check_static.py` requires Playwright Chromium (`uv run playwright install chromium`).

## Hosting and Git

- **Authoritative live host**: The Render dashboard owns live production via the paid Docker service (`Dockerfile`, Gunicorn, Frankfurt), which auto-deploys every commit on `main`.
- **Proposed static target**: `render.yaml` defines an un-synced free Render Static Site (`dist` publish path via `export_static`) and has no effect until the owner completes cutover (see `README.md` `## Render cutover`).
- **PR and branch rules**: Never push directly to `main`. Land every change via a pull request after CI passes (`pytest`, `check --deploy`, `export_static`, and `check_static.py`). Keep at most one pull request open at a time until PR previews are confirmed off on the live Render dashboard service.
- **Branch and commit conventions**: Use `feature/*`, `hotfix/*`, `chore/*`, `claude/*` (AI work that fits nothing else), `implement-spec*`, or `publish/<slug>` branches, and Conventional Commits (`feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`).

## Content rules

Notes live in `content/notes/`. `core/posts.py` silently skips files without valid YAML frontmatter, required keys (`title`, `date`, `slug` presence, `type`, `author`), a valid `type` (`note`/`essay`, or legacy `blog`/`article`), `author: Syafiq Kay`, or a valid `date`. Separately, Django's `<slug:slug>` route (`core/urls.py`) requires `slug` to match `[a-zA-Z0-9_-]` for `core:note-detail` URL reversal. See `.claude/commands/publish.md` and `core/posts.py` for the full frontmatter schema.

- Never change a published `slug`; it is the canonical URL.
- Avoid Markdown `*emphasis*`, `**bold**`, and inline `<em>`/`<strong>`/`<i>`/`<b>` tags in abstracts and bodies (`folio.contracts.Reading` rejects faux-serif tags).
- Publish new notes with `/publish <file>` (`.claude/commands/publish.md`, which creates `publish/<slug>`). Edit homepage copy in `core/views.py` and `core/context_processors.py`.

## Publication policy

Deny by default. Content clears every rule or it stays off the site. Stop and ask Syafiq if any rule is unclear.

1. Nothing about employers: no grievances, disputes, colleagues, or internal process.
2. Practice reflections are allowed only if they meet GPhC confidentiality standards. Describe patterns or clearly labelled composites only, never a real encounter (even de-identified). No patient may be identifiable alone or in combination with other details, including to themselves. Every practice draft must pass all checks before merge:
   - No names, ages, dates, locations, stores, sites, or rare details.
   - No detail someone could recognise as their own encounter.
   - Specific enough to teach something, general enough to fit many encounters.
   - A pattern or composite, never a single real encounter.
   - No colleague or employer material (rule 1).
   The owner decides on every practice draft; never publish one autonomously.
3. No finances.
4. Pharmacy appears as expertise and analysis, never as reportage of working life.
5. Tools receive no user data at the server.
6. Keep zero runtime coupling between the public site and private systems (`~/Repos/wiki`); vault-derived content reaches the site only through a reviewed pull request diff.

Sources: GPhC [In practice: guidance on confidentiality](https://assets.pharmacyregulation.org/files/2025-12/gphc-in-practice-guidance-on-confidentiality-updated-november-2025.pdf) and [Demonstrating professionalism online](https://assets.pharmacyregulation.org/files/2024-11/Demonstrating-professionalism-online-January-2024.pdf).

## Tools (`/tools/`)

Any future `/tools/` page will be used on shared work computers where clinical detail may be entered. Architectural constraints:

- Client-side HTML, CSS, and vanilla JS only; no runtime JS outside tool pages that require it.
- No form `POST`, `fetch`, XHR, WebSocket, analytics, cookies, `localStorage`, `sessionStorage`, or login.
- Display a visible notice that nothing entered leaves the device or is stored, plus a clear button, print styles, and mobile layout.

## Code conventions

- Python and template filenames use lowercase with underscores.
- Reuse `folio` templates, F3 fonts, light tokens (`#f7f6f2` paper, `#34344a` ink, `#ff4f40` coral), and D1 dark tokens (`#17191c` paper); avoid external CSS/font CDNs and inline `<style>` tags.
