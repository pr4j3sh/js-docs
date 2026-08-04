# AGENTS.md

## What this is

A Docusaurus 3.7 static documentation site. It is also a template: users scaffold it into their projects via `npm create @pr4j3sh/frames@latest js-docs docs`, then fill in their own docs. Content in `docs/` (getting-started/installation/usage) is user-facing template prose.

## Commands

Node >= 18, npm. There is **no lint, test, or typecheck** — the only verification is a production build.

- `npm start` — dev server (port 3000)
- `npm run build` — production build; this is the check to run before finishing changes
- `npm run serve` — serve the built site
- `npm run clear` — clear Docusaurus cache (`.docusaurus/`) when the dev server acts stale

## Critical: `sidebars-api.js` is generated, not committed

`sidebars.js` imports `./sidebars-api.js`, which does **not** exist in the repo. It is produced by `jsdoc-to-mdx` when the API docs are generated (see README: `config.json` + `jsdoc.json`, then `npx jsdoc-to-mdx -c config.json`). Until then, `npm start` / `npm run build` fail with a module-not-found.

Do not "fix" this by deleting the import or creating a stub `sidebars-api.js` — the API sidebar is meant to be generated.

## Customizing: the `info` object

`docusaurus.config.js` has a top-level `info` object (`name`, `tagline`, `functionName`). It is the single place to customize branding. Navbar and footer link to `docs/api/${info.functionName}`, a doc that only exists after API docs are generated. Changing `functionName` requires regenerating the API docs to match, or the build breaks.

## Gotchas

- `onBrokenLinks: "throw"` — the build fails on any broken internal link (navbar, footer, docs). Check `npm run build` output after any link/path edits.
- i18n mismatch: `docusaurus.config.js` declares only `locales: ["en"]`, but the README/docs `config.json` example uses `ko` and a `localesDir`. Don't follow the example blindly; adding locales requires updating the Docusaurus config.
- `remark-breaks` is enabled: single line breaks in markdown render as `<br>`.
- Doc pages carry frontmatter (`title`, `id`, `slug`) that sidebar entries reference — keep ids/slugs in sync when renaming.

## Layout

- `docs/` — doc content (md files with frontmatter)
- `src/pages/` — React homepage (`index.js`, `markdown-page.md` is a leftover example)
- `src/css/custom.css` — theme colors (light + dark via `[data-theme="dark"]`)
- `static/` — favicon, logos, social card
- `docs/api/` and `sidebars-api.js` — generated, not in the repo
