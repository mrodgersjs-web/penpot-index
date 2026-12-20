# Local run

Cloud (fastest): https://design.penpot.app

Local with Docker: Penpot ships images `penpotapp/frontend`, `penpotapp/backend`, `penpotapp/exporter`, `penpotapp/mcp`, `penpotapp/media-processor`, plus PostgreSQL and Valkey/Redis. Use the official compose from the Penpot docs, or the Helm chart in mrodgersjs-web/penpot-helm. On this Mac, Docker Desktop lives at /Applications/Docker.app and the CLI at /Applications/Docker.app/Contents/Resources/bin/docker; start the app first, then `docker ps` to confirm the daemon is up.

MCP only (no local Penpot needed): `npx -y @penpot/mcp@latest` against design.penpot.app.
