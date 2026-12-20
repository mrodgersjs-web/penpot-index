# Penpot Index

Penpot, the open-source design platform, plus the top skills, templates, playbooks, and bots around it, all forked into `mrodgersjs-web`.

Penpot itself: https://github.com/penpot/penpot (63,633 stars, Clojure, MIT/Apache-2.0). Fork: https://github.com/mrodgersjs-web/penpot (develop branch).

## Quick start

1. Open Penpot at https://design.penpot.app (cloud) or run it locally with Docker (see `playbooks/local-run.md`).
2. Start the official MCP server: `npx -y @penpot/mcp@latest`
3. Load the Penpot MCP plugin in Penpot and connect it to the server.
4. Use the `/penpot` skill in Aside or Antigravity, or the `ar27111994/penpot-mcp` agent skill.

## Forks

### Core
| Fork | Upstream | What |
|---|---|---|
| mrodgersjs-web/penpot | penpot/penpot | Penpot itself, develop branch |
| mrodgersjs-web/penpot-mcp | penpot/penpot-mcp | Official MCP server (archived 2026-02-03, now in penpot/penpot/mcp) |
| mrodgersjs-web/penpot-files | penpot/penpot-files | Publicly released files and assets |
| mrodgersjs-web/penpot-docs | penpot/penpot-docs | Website and documentation |
| mrodgersjs-web/penpot-helm | penpot/penpot-helm | Helm charts |
| mrodgersjs-web/penai | penpot/penai | AI applied research |

### MCP and AI agents
| Fork | Upstream | What |
|---|---|---|
| mrodgersjs-web/penpot-mcp-1 | montevive/penpot-mcp | Penpot MCP server |
| mrodgersjs-web/penpot-mcp-2 | ar27111994/penpot-mcp | AI-agent skill for design systems, prototypes, tokens, design-to-code |
| mrodgersjs-web/penpot-ai-kit | penpot/penpot-ai-kit | Penpot AI kit |
| mrodgersjs-web/penpot-wizard | HelloXesca/penpot-wizard | AI chat plugin: builds editable screens, components, design systems |

### Plugins and templates
| Fork | Upstream | What |
|---|---|---|
| mrodgersjs-web/penpot-plugins | penpot/penpot-plugins | Plugin repo with examples and libraries |
| mrodgersjs-web/penpot-plugin-starter-template | penpot/penpot-plugin-starter-template | Starter template for Penpot plugins |
| mrodgersjs-web/penpot-plugins-samples | penpot/penpot-plugins-samples | API examples to start your own plugin |
| mrodgersjs-web/penpot-exporter-figma-plugin | penpot/penpot-exporter-figma-plugin | Penpot exporter Figma plugin |
| mrodgersjs-web/penpot-export | penpot/penpot-export | Export design tokens to CSS, SCSS, or JSON |
| mrodgersjs-web/penpot-design-skills-plugin | bergside/penpot-design-skills-plugin | Generate design md skill files based on TypeUI |
| mrodgersjs-web/penpot-desktop | author-more/penpot-desktop | Desktop application for Penpot |
| mrodgersjs-web/figpot | betagouv/figpot | Figma to Penpot converter and synchronizer |

## Skills
See `skills/` for the Aside/Antigravity skill and the agent skill install notes.

## Templates
See `templates/` for plugin starter templates and design file sources.

## Playbooks
See `playbooks/` for local run, MCP setup, and design-to-code workflows.

## Bots
See `bots/` for AI chat and design-system bots.
