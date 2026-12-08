# docatlas

Search a documentary catalogue, read film details, and check where to watch by country. docatlas is a local forwarding client for the hosted MCP service at iwonder.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_documentaries`** — Search the iWonder catalogue of documentaries. Required: `query`.
- **`get_film`** — Full metadata for one documentary on iWonder: synopsis, director, genres, topics, runtime, age rating and a deep link to the film page. Required: `id_or_slug`.
- **`where_to_watch`** — Can the viewer watch this documentary in their country — free on iWonder, with an iWonder Plus subscription, or on which streaming services? Required: `id_or_slug`, `country`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/docatlas mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "docatlas": {
      "command": "npx",
      "args": ["-y", "@reneturcios/docatlas", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/docatlas
docker run --rm ghcr.io/cloudcorprecords/docatlas search_documentaries '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
docatlas search_documentaries '{"query":"test query"}'
docatlas get_film '{"id_or_slug":"example-slug"}'
docatlas --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://iwonder.com/api/mcp/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so docatlas sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `docatlas error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 3 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
