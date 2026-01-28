# hermes-proxy

A baseline MCP proxy for [Hermes](https://hermes.teleport.computer). Passes through tool calls to upstream Hermes without modification. Intended as a development scaffold for extending private sandbox functionality.

## Running

```
docker compose up --build -d
```

Or directly:

```
npm install
npm run dev
```

Configure your MCP client to connect to `http://localhost:3001/mcp/sse`.

## Tools

- `write_to_hermes` - Write entries to the public Hermes notebook (proxied directly)
- `search_hermes` - Search the Hermes notebook
- `save_private` - Stub for private local storage (not yet implemented)
