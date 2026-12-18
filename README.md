# entoli-mcp

Serves Entoli's OAuth client document for MCP servers at
https://mcp.entoli.byterepair.io/oauth/client.json.

Nothing is kept here but the workflow: it takes `tool/mcp/oauth-client.json`
from [ByteRepair/entoli](https://github.com/ByteRepair/entoli) at its latest
release, daily, and deploys it to Pages. Run it by hand with a ref to deploy
another.
