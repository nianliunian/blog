# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Astro 5 static blog (GitHub Pages, base path `/blog` in production, `/` in dev unless `SITE_BASE` is set) with Tailwind, KaTeX, Shiki, Mermaid, Giscus comments. Content comes from pre-generated Markdown artifacts (Notion sync, external article import, local writing) — the Astro runtime never fetches external content at build time. Node.js 22+ required.

Canonical docs (read before changing architecture/CI/config): `docs/architecture.md`, `docs/ci-workflow.md`, `docs/configuration.md`, `docs/config-audit.md`, `scripts/README.md`, and the repo skills in `.skills/blog-dev-standards/SKILL.md` and `.skills/blog-post-translation/SKILL.md`.

## Commands

```bash
npm run dev                 # astro dev
npm run build               # astro build -> dist/
npm run preview             # serve built site (port 4173 the Playwright config expects)
npm run check               # astro check (Astro/TypeScript)
npm run lint                # format:check + md:lint (markdownlint-cli2 + underscore-emphasis check)
npm run format              # Prettier write (astro plugin)
npm run md:lint             # markdownlint + scripts/check-markdown-underscore-emphasis.ts
npm run depcruise:lint      # enforce Runtime/Scripts layering rules (.dependency-cruiser.cjs)
npm run config:audit        # audit YAML config consumption (exit 1 on SHADOWED/UNUSED)

npm run test                # vitest run --coverage (enforces coverage thresholds)
npm run test:watch          # vitest watch
npx vitest run tests/unit/slug.test.ts          # single test file
npx vitest run -t "slug utilities"              # single test by name

npm run test:e2e            # playwright install + build + playwright test (preview at /blog/)
PLAYWRIGHT_TEST_BASE_URL=http://127.0.0.1:4173/blog/ npx playwright test tests/e2e/blog.spec.ts -g "pagination"   # single e2e (build + preview must be running)
npm run test:ci             # check + test + test:e2e + build
npm run ci                  # playwright install + test:ci

# Content operations (tsx scripts, auto-run lint via npm lifecycle hooks)
npm run notion:sync                                      # Notion -> src/content/blog/notion/
npm run import:content -- --url="<URL>" [--dry-run] [--allow-overwrite] [--html-file=...] [--use-first-image-as-cover]
npm run delete:article -- --target=<slug|path> [--delete-images] [--dry-run]
```

CI (`validation.yml`) additionally runs `npm run depcruise:lint` between lint and unit tests; `npm run test:ci` does not include it, so run it explicitly. Docs (README/docs) are written in Chinese.

## Architecture and layering

```text
External sources (Notion, Zhihu/WeChat/Medium URLs, local .md)
        │  scripts/ (Node via tsx)
        ▼
Content artifacts: src/content/blog/{notion,wechat,zhihu,others}/*.md
                   src/content/scalingBook/*.md
                   public/images/<source>/<slug>/*
        │  astro build (src/ runtime)
        ▼
dist/ static site
```

- **Runtime `src/`** must never import from `scripts/`. **Scripts `scripts/`** may import only `src/config/paths.ts` and `src/lib/slug/` from `src/` (enforced by `.dependency-cruiser.cjs`; runtime modules must use env/path copies, not `scripts/utils.ts`).
- `scripts/` modules organize by domain: `scripts/import/adapters/` (playwright adapters `zhihu`, `medium`, `wechat`, `others` selected by `resolveAdapter` priority), `scripts/markdown/` (shared post-processing pipeline: translation via DeepSeek or identity/mock, code-fence language detection, underscore-emphasis guard, math cleanup), `scripts/logger/` (structured JSON/pretty logging with secret redaction, see `scripts/LOGGER.md`), `scripts/slug-registry.ts` (slug ownership/source URL normalization).
- Script entrypoints guard CLI execution (`import.meta.url === process.argv[1]` or `NODE_ENV !== 'test'`) so tests can import helpers.
- `src/lib/` is domain-driven: `slug/` (single source of truth for slug generation/normalization/`buildPostUrl`), `content/` (post queries, tags, dates, TOC tree, columns, scaling book metadata), `markdown/` (remark/rehype plugins wired in `astro.config.mjs`), `site/` (`withBase`, `resolveAssetUrl`), `ui/` (client interaction helpers), `theme/`. Do not create generic `utils/`/`helpers/` directories.
- `public/images/` holds downloaded images referenced from Markdown as `/images/<source>/<slug>/...`.

## Content and routing

- Collections defined in `src/content/config.ts`: `blog` (frontmatter requires `title`, `date`, `tags`, `status`; optional `updated`, `cover`, `source_url`, `source_author`, `imported_at`, `comments`, `lang`, `translatedFrom`, `source`) and `scalingBook` (13 chapters, `chapter/order/part/partTitle/sourcePath/sourceCommit`).
- Tags come exclusively from frontmatter `tags` — never auto-generated.
- Routes: `src/pages/[...slug].astro` (posts), `page/[page].astro` (pagination), `tags/`, `archive.astro`, `about.astro`, `columns/index.astro` (catalog from `src/lib/content/columns.ts`), `scaling-book/` and `scaling-book/[chapter].astro`. Post URLs and base path logic go through `src/lib/slug/buildPostUrl`.
- Markdown render pipeline: remark (`remarkMath`, `remarkGfm`, `remarkNotionCompat`, `remarkCodeMeta`, `remarkPrefixImages`) and rehype (`rehypeKatex`, `rehypeMermaid`, `rehypePrettyCode`, `rehypeLocalizedFootnotes`, `rehypeHeadingLinks`, `rehypeExternalLinks`). `syntaxHighlight: false`; `rehypePrettyCode` does light+dark Shiki highlighting and copy button markup. Mermaid blocks render client-side in `src/scripts/mermaid.client.ts`.
- Markdownlint ignores `src/content/blog/*/**` and `src/content/scalingBook/**`; Prettier ignores `src/content/scalingBook`.

## YAML configuration

Site config lives in `src/config/yaml/*.yml` (site, nav, home, post, theme, layout, typography, components, profile), consumed only through `src/config/loaders/*` (Zod-validated, `get*Config()` accessors; YAML is imported via `@rollup/plugin-yaml` in both Astro and Vitest configs). Never hardcode styling/behavior that a YAML config controls — map config values through functions like `src/lib/ui/alignment.ts`; new config needs schema + mapping function + enum-covering unit tests. `npm run config:audit` must stay clean.

Paths are centralized in `src/config/paths.ts` (env overrides `PROJECT_ROOT`, `BLOG_CONTENT_DIR`, `PUBLIC_IMAGES_DIR`, `ARTIFACTS_DIR`, etc. are honored by tests).

## Tests

- Vitest (`vitest.config.ts`): include `tests/*.test.ts`, `tests/unit/**/*.test.ts`, `tests/integration/**/*.test.ts`, node environment, jsdom available. Coverage thresholds: lines/statements/functions 80, branches 75; `scripts/content-import.ts`, `scripts/delete-article.ts`, `scripts/markdown/index.ts`, `src/config/env.ts` are excluded.
- Playwright (`playwright.config.ts`): tests in `tests/e2e`, chromium only, starts `npm run preview -- --host --port 4173` and resolves `baseURL` from `PLAYWRIGHT_TEST_BASE_URL` or `http://127.0.0.1:4173/blog/`. E2E tests depend on real built content (specific slugs like `flashattention`, all 13 scaling-book chapters, columns catalog).
- `scripts/content-import.ts` supports `--html-file` for offline Zhihu HTML parsing without Playwright.
- Fixtures live in `tests/fixtures/`.

## CI and content workflows

- `validation.yml` (PR/push to main): type check, lint, depcruise, unit tests, build, E2E, then HTTP smoke test of `dist/`.
- `deploy.yml`: build + GitHub Pages deploy on main.
- Manual/scheduled content workflows (`sync-notion.yml`, `import-content.yml`, `delete-article.yml`) run the scripts and open PRs on `chore/*` branches; edit scripts' flags/env vars with `scripts/README.md` and workflow inputs kept in sync. `sync-notion.yml` sets `LOG_FORMAT=json`.
- `link-check.yml` uses lychee in local-only mode (`.lychee.toml`, `scheme = ["file"]`, ignores `src/content/scalingBook`).
- Translation during sync/import: `MARKDOWN_TRANSLATE_ENABLED=1`, `MARKDOWN_TRANSLATE_PROVIDER=deepseek|identity|mock`, `DEEPSEEK_API_KEY` (optional cache under `.cache/`).

## Working conventions

- Keep changes minimal and scoped; do not refactor unrelated code or add heavy dependencies.
- Docs edits should be short, task-related, and written in Chinese.
- For article translation/content repair tasks, follow `.skills/blog-post-translation/SKILL.md` (preserve technical hard facts, single H1, continuous heading levels, Pangu spacing, full-line processing, strip boilerplate/citations) and only modify the specified post files.
- Verify with the relevant commands before claiming completion; the repo standard is `npm run check`, `npm run lint`, `npm run test`, `npm run depcruise:lint`, `npm run test:e2e`, `npm run build` (or `npm run ci` for the full gate).
