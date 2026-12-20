# MCP setup

1. Start the server: `npx -y @penpot/mcp@latest` (Node 20+).
2. Open Penpot (design.penpot.app or local), load the Penpot MCP plugin, connect it to the server.
3. Connect the client: Aside MCP server `penpot` (stdio, `npx -y @penpot/mcp@latest`), Antigravity via `~/.agents/skills/penpot` and `~/.agents/commands/penpot.md`.
4. Tools: execute_code, high_level_overview, penpot_api_info, export_shape, import_image. Batch writes (~10 ops per call), verify structure over export.
