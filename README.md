# copilot-mcp-client

Public OAuth client metadata document (CIMD) that lets the GitHub Copilot app on my machine sign in to remote MCP servers such as the ElevenLabs MCP server (`https://api.elevenlabs.io/v1/mcp`).

- Served at `https://jeffrey-groneberg.github.io/copilot-mcp-client/client-metadata.json`, which is also the OAuth `client_id`.
- Public client using PKCE. It contains no secrets.
- Callbacks are loopback-only (`http://127.0.0.1:47321/`), as required by the ElevenLabs authorization server.