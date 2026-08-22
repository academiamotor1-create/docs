# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Mintlify documentation site (the Mintlify starter kit). There is no application code — the repository is a tree of MDX content pages plus a single `docs.json` configuration file that Mintlify's static-site tooling renders.

## Commands

```bash
npm i -g mint          # install the Mintlify CLI (one-time)
mint dev                # serve the docs locally at http://localhost:3000, run from the directory containing docs.json
mint dev --port 3333     # serve on a specific port if 3000 is taken
mint broken-links        # check the site for broken internal/external links
mint update               # update the CLI if the local preview doesn't match production
```

There is no build, lint, or test suite — `mint dev` (local preview) and `mint broken-links` are the only verification tools available. After editing content, run `mint dev` to confirm pages render and `mint broken-links` if links were added or changed.

## Architecture

- **`docs.json`** is the single source of truth for site structure: theme/colors, the `navigation.tabs → groups → pages` tree, navbar links, and footer. **Every new page must be added to `docs.json` or it will not appear in the sidebar** (it's still reachable via search/direct link, but hidden from nav).
- Page paths in `docs.json` are the MDX file path relative to the repo root, **without the `.mdx` extension** (e.g. `"essentials/settings"` → `essentials/settings.mdx`).
- Navigation is organized into two tabs: **Guides** (`index`, `quickstart`, `development`, then `essentials/*` and `ai-tools/*`) and **API reference** (`api-reference/*`).
- **`api-reference/openapi.json`** is the OpenAPI spec backing the API reference tab. Individual endpoint pages under `api-reference/endpoint/*.mdx` are thin wrappers that bind to a spec operation via frontmatter, e.g. `openapi: 'GET /plants'` — the page body is otherwise auto-generated from the spec, not hand-written.
- **`snippets/`** holds reusable MDX fragments (text, exported variables, or exported component functions) that other pages `import` by path, e.g. `import SnippetIntro from '/snippets/snippet-intro.mdx'`. Files here are never rendered as standalone pages.
- The top-level `api` folder name is reserved by Mintlify's Next.js-based renderer — API-reference-style content must live under a nested name like `api-reference/`, never a top-level `api/`.
- Every content page is MDX with required YAML frontmatter (`title`, `description`, optional `icon`), and can use Mintlify's built-in components (`Card`, `Columns`, `Steps`, `Note`, `Warning`, `Info`, `AccordionGroup`/`Accordion`, `CodeGroup`, `Frame`, etc.) — see `essentials/markdown.mdx` and `essentials/code.mdx` for the available set.
- `ai-tools/*.mdx` documents how to use this docs site with Cursor, Claude Code, and Windsurf — not instructions for developing the site itself.

## Deployment

Production deploys are automatic: once the Mintlify GitHub app is installed, pushes to the default branch propagate to the live site. There is no separate deploy command or CI build step in this repo.
