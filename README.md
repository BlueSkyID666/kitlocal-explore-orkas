# KitLocal Explore — Open AI & Developer Catalog

[![Explore Live](https://img.shields.io/badge/Live%20Catalog-kitlocal.dev%2Fexplore-2548e0?style=flat-square)](https://kitlocal.dev/explore)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-16a34a?style=flat-square)](./CONTRIBUTING.md)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-db2777?style=flat-square&logo=githubsponsors)](https://github.com/sponsors/duc99nd)

This public repository holds the curated, daily-synced dataset that powers **[KitLocal Explore](https://kitlocal.dev/explore)** — an open directory of high-signal **MCP servers, Agent Skills, AI prompts, coding tools, SDKs/libraries, templates, and engineering workflows**.

Instead of keeping resource lists buried in private bookmarks or stale blog posts, everything here lives as structured, human-reviewed YAML files, verified with SHA-256 checksums, and synced daily with fresh upstream metadata.

---

## What's Inside

| Path | Description |
| --- | --- |
| `resources/mcp/` | Verified Model Context Protocol (MCP) servers with client config snippets & source evidence |
| `resources/skill/` | Curated Agent Skills for Claude Code, Codex, Gemini CLI, Cursor & Copilot |
| `resources/prompt/` | Structured, reusable engineering prompts |
| `resources/tool/` | AI coding assistants, CLIs, and developer tools |
| `resources/library/` | AI & agent SDKs/frameworks (TypeScript, Python, Java, etc.) |
| `resources/template/` | Project rules, `CLAUDE.md` / `AGENTS.md`, and workspace starters |
| `resources/workflow/` | End-to-end engineering & AI-assisted SDLC workflows |
| `config/skills-sources.json` | Public GitHub repositories indexed automatically into the Agent Skills directory |
| `config/sources.yaml` | Upstream GitHub / npm / MCP Registry metadata sources refreshed daily |
| `manifest.json` & `versions/` | Auto-generated, SHA-256-verified snapshots published by the daily sync job *(do not edit manually)* |

---

## Contribute via Pull Request

Pull Requests are warmly welcome! Whether you maintain an **MCP server**, authored a useful **Agent Skill**, or want to share a battle-tested **prompt / workflow / library**, you can add it directly via PR:

1. Fork this repository and create a branch from `published`.
2. Add a new YAML file under `resources/<type>/<slug>.yaml` (copy an existing entry of the same type as a template) — or add a public skill repository to `config/skills-sources.json`.
3. Open a Pull Request with real upstream links (`sourceUrl` / `docsUrl`) and license info.
4. Once merged into `published`, the daily sync job automatically validates, builds a SHA-256-verified snapshot, and publishes your contribution live to **[kitlocal.dev/explore](https://kitlocal.dev/explore)**.

See **[CONTRIBUTING.md](./CONTRIBUTING.md)** for full schema guidelines and examples.

---

## Sponsor & Support KitLocal

**[KitLocal](https://kitlocal.dev)** is a free, privacy-first suite of **570+ browser tools** (490+ running 100% locally in your browser with WebAssembly & WebGPU, zero sign-up, zero invasive ad trackers) plus this open Explore catalog.

If KitLocal saves you time — or your team wants to reach developers ethically — consider supporting the project:

- **Direct Sponsorship (cookie-free static placement):** [kitlocal.dev/advertise](https://kitlocal.dev/advertise)
- **Contribute resources & improvements:** Open a PR or Issue right here
- **Contact:** `contact@kitlocal.dev`
