# AGENTS.md

Hugo static blog for `https://lobovit.github.io/`. Source lives in this `blog/` directory; the git repo root is the **parent** directory and is almost entirely generated output.

## Commands

Run from `blog/` (the repo root has no Hugo config):

```bash
hugo server -D   # dev server; includes drafts; serves from memory (no disk writes)
hugo             # production build; writes to repo root via publishDir: '..'
```

- `hugo` is **not on PATH** in this Windows environment — install/pin Hugo Extended v0.161+ before building.
- **Never** pass `--cleanDestinationDir`: with `publishDir: '..'` it would delete this source directory.
- There is no test/lint/Node toolchain; a successful `hugo` build is the verification step.
- `blog/public/` is a stale, gitignored old build — not the publish target.

## Generated output (do not edit)

- `hugo` writes to the repo root: `index.html`, `index.xml`, `sitemap.xml`, `css/`, `vendor/`, `post/`, `page/`, `tags/`, `en/`, and one directory per post basename (`comp01/`, `01-ai-setup/`, …).
- Those root files/dirs are build artifacts even when they look like source. Edit `content/`, `layouts/`, or `themes/lobovit/` instead.
- Root output can be stale (removed posts leave empty dirs). Rebuild before committing generated files.

## Content

- Posts: `content/post/*.org` — Org-mode body with TOML frontmatter delimited by `+++`.
- Pages: `content/page/*.md`; `content/en/page/*.md` builds to `/en/page/...` but is **not** wired as i18n (no `languages` key in `config.yml`).
- Most posts are drafts (`draft = true`, ~24 of 30), so a plain `hugo` publishes only the non-draft set.
- Permalinks: `post: /:contentbasename/` → `/comp01/`, not `/post/comp01/`.
- Post images live in `content/post/images/` and are referenced as `/post/images/...`.
- `content/post/.venv/` is an unrelated Python venv (Hugo ignores dot-dirs); don't search or edit it.

## Theme / templates

- Custom theme in `themes/lobovit/`; CSS is hand-written at `themes/lobovit/static/css/main.css` (no build pipeline).
- Override precedence: `layouts/` > `themes/lobovit/layouts/`. Current override: `layouts/_default/_markup/render-codeblock.html` (Mermaid `<div>` + `.Page.Store` flag).
- Syntax highlighting is **Prism.js**, loaded manually in `themes/lobovit/layouts/_default/baseof.html`; Hugo Chroma is bypassed. Adding a language needs a new `vendor/prism/prism-<lang>.min.js` plus a `<script>` tag there.
- CSS is cache-busted as `css/main.css?v=4` in `baseof.html`; bump `v` after editing CSS.
- Mermaid renders client-side from `vendor/mermaid/mermaid.min.js`; write `#+BEGIN_SRC mermaid` blocks in Org.
- Shortcode: `{{< video src="..." >}}`.

## Config / deploy

- `config.yml` — real Hugo config (`baseURL`, `publishDir: '..'`, goldmark `unsafe`, tag taxonomy, permalinks).
- `_config.yml` — Jekyll stub for GitHub Pages; ignore it.
- `static/` is copied to the site root (e.g., `cv.pdf`).
- No CI/CD: deploy is manual — run `hugo` from `blog/`, then commit + push.
- On this machine git may fail with "dubious ownership"; prefix commands with `git -c safe.directory='*'`.
