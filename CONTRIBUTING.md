# Contributing to KitLocal Explore Data

Thank you for helping grow an open, high-signal catalog of AI & developer resources for **[kitlocal.dev/explore](https://kitlocal.dev/explore)**!

## Ways to Contribute

- **Open a Pull Request** directly to add or update YAML entries (fastest path to publishing).
- **Open a Structured Issue** if you prefer not to write YAML:
  - [Suggest a new resource](https://github.com/duc99nd/kitlocal-explore-data/issues/new?template=01-suggest-resource.yml)
  - [Report a broken link or metadata fix](https://github.com/duc99nd/kitlocal-explore-data/issues/new?template=02-update-or-fix.yml)

## What You Can Add

- **New curated resource (`resources/<type>/<slug>.yaml`):**
  - `mcp` — Model Context Protocol servers
  - `skill` — Reusable Agent Skills
  - `prompt` — Structured engineering prompts
  - `tool` — AI coding & developer tools
  - `library` — AI / agent SDKs and frameworks
  - `template` — Reusable repo/agent templates
  - `workflow` — Multi-step developer workflows
  - `plugin` — IDE & agent plugins/extensions
- **New Agent Skills repository (`config/skills-sources.json`):** Add an open-source GitHub repo containing `SKILL.md` files with a clear open-source license.
- **Fixes & updates:** Broken links, outdated client configs, improved descriptions, or license corrections.

## Pull Request Guidelines

1. **Base your PR on `published`.**
2. **Do not edit generated files manually:** Leave `manifest.json`, `changes.json`, `skills-index.json`, `versions/`, and `sync/` untouched — the automated sync job regenerates and SHA-256-verifies them after merge.
3. **Use real public evidence:** Include working `sourceUrl` / `docsUrl` and accurate `license` metadata (`spdxId`, `name`, `url`). Never put real API keys, personal tokens, or affiliate spam in examples (use placeholders like `<YOUR_API_KEY>`).
4. **Match existing file format:** Copy an existing entry in the same `resources/<type>/` folder and update `id`, `slug`, `title`, `summary`, `tags`, `topics`, and `publishedAt` / `editorialUpdatedAt` (`YYYY-MM-DD`).

### Example: Adding an MCP Server (`resources/mcp/<slug>.yaml`)

```yaml
id: mcp-example-tool
slug: example-tool
type: mcp
title: Example Tool MCP Server
summary: Concise one-sentence summary of what this MCP server enables for AI assistants.
serverName: com.example/example-mcp-server
requiresAuth: no
tags:
  - mcp
  - developer-tools
topics:
  - agent-building
useCases:
  - Describe a concrete, practical task developers can run with this server.
publisher:
  name: Example Publisher
  url: https://github.com/example-org
sourceUrl: https://github.com/example-org/example-mcp-server
docsUrl: https://github.com/example-org/example-mcp-server
license:
  spdxId: MIT
  name: MIT License
  url: https://github.com/example-org/example-mcp-server/blob/main/LICENSE
  source: editorial
publishedAt: 2026-12-08
editorialUpdatedAt: 2026-12-08
```

## Review & Publishing

Every PR is reviewed for accuracy, working links, and clean schema validation. Once merged into `published`, the automated sync service validates the catalog, builds a new versioned snapshot, and triggers live revalidation on **https://kitlocal.dev/explore**.

## Support KitLocal

KitLocal and this open catalog are maintained independently and stay free to use:

- **GitHub Sponsors:** [github.com/sponsors/duc99nd](https://github.com/sponsors/duc99nd)
- **Support page (GitHub Sponsors & VietQR):** [kitlocal.dev/support](https://kitlocal.dev/support)
- **Company sponsorships:** [kitlocal.dev/advertise](https://kitlocal.dev/advertise)
