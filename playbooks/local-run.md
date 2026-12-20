# Local run

Live on rig36gb (192.168.68.52): Penpot 2.20.0 at http://192.168.68.52:9001, compose at `~/rig-apps/penpot/docker-compose.yml`. Containers: rig-penpot-frontend (9001), rig-penpot-backend, rig-penpot-exporter, rig-penpot-pg, rig-penpot-valkey, rig-penpot-mcp (4401-4402, added 2026-12-19).

MCP endpoint: http://192.168.68.52:4401/mcp (Streamable HTTP, GET returns 405, POST works). Stdio: `npx -y mcp-remote http://192.168.68.52:4401/mcp --allow-http`.

Cloud fallback: https://design.penpot.app

Docker images: penpotapp/frontend, penpotapp/backend, penpotapp/exporter, penpotapp/mcp, penpotapp/media-processor, plus PostgreSQL and Valkey. Helm chart: mrodgersjs-web/penpot-helm.
