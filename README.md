# LP Agent Docs

Source for the LP Agent documentation site, built with [Mintlify](https://mintlify.com). This is a docs repo, not an app: there is no `package.json` and no `npm run ...` scripts.

`docs.json` is the source of truth for the site's structure: navigation, tabs, languages, theme, navbar, footer and API reference wiring. If prose in a page disagrees with `docs.json` or `api-reference/openapi.json`, trust the config.

## Local preview

You need Node.js 19 or newer and the Mintlify CLI:

```bash
npm i -g mintlify
```

Run every Mintlify command from the repo root (the folder that holds `docs.json`):

```bash
mintlify dev                # preview at http://localhost:3000
mintlify dev --port 3333    # use another port
mintlify broken-links       # check links before you ship
```

## Where to edit

| What you change | Where |
| --- | --- |
| Navigation, tabs, navbar, footer, theme | `docs.json` |
| API endpoints, schemas, auth | `api-reference/openapi.json` (the API Reference pages are generated from it through `navigation.tabs[].openapi` in `docs.json`) |
| Content pages | Root `.mdx` files and section folders (`features/`, `integration/`, `tutorials/`, ...) |
| Chinese pages | `zh/`, same relative paths as the English pages |
| Screenshots | `images/app/` |

## Languages

The site has two languages, set in `docs.json` under `navigation.languages`:

- English (`en`, default): pages at the repo root.
- Simplified Chinese (`cn`): pages under `zh/` with the same relative paths.

When you add, rename or change an English page:

1. Make the same change to its `zh/` copy.
2. Update both language blocks in `docs.json`. A page path may appear in only one language.

In `zh/` pages:

- Internal links point to `/zh/...`.
- UI labels stay in English, and code blocks stay identical to the English page.
- The app also has a Simplified Chinese mode (Account panel > **Language**) whose labels differ from the English ones. Until the `zh/` pages switch to those labels, a new label may carry its 中文 app label in brackets.

The Chinese API Reference tab reuses `api-reference/openapi.json` and generates its pages into `zh/api-reference`.

## Screenshots

- Put them in `images/app/`.
- Blur every wallet address (yours, leaders', pool owners') before you add one.
- Captions of screenshots that show sample numbers say "Example data".

## Writing rules

Never write the em dash character (U+2014) in any language, including the Chinese double dash (two U+2014 in a row). Check before you commit; this must print nothing and exit 1:

```bash
git grep -nIF -e "$(printf '\342\200\224')"
```

## Checklist before you push

- [ ] `mintlify dev` renders the changed pages in both languages.
- [ ] `mintlify broken-links` passes.
- [ ] English and `zh/` pages match, and both language blocks in `docs.json` list them.
- [ ] Screenshots have wallet addresses blurred.
- [ ] The em dash check prints nothing.

## Publishing

The Mintlify GitHub App deploys the site. Pushing (or merging a PR) to `main` publishes to production. There is no CI in this repo to catch mistakes, so run the checklist above yourself.

## Troubleshooting

- **`mintlify dev` won't start:** run `mintlify install` to reinstall its dependencies. If it still fails, delete `~/.mintlify` and run `mintlify dev` again.
- **Every page loads as a 404:** you are not in the repo root. `cd` to the folder that holds `docs.json`.

## Optional tooling

`.cursor/mcp.json` points to a local MCP server (`datapilot` at `http://localhost:7701/sse`). It is optional local tooling and plays no part in deployment.

## For AI agents

[`AGENTS.md`](AGENTS.md) holds the same rules in a compact form for coding agents. Keep the two files in sync when a rule changes.
