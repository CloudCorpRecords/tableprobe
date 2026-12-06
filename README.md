# tableprobe

Query, compare and summarise a published dataset with full provenance and citation. tableprobe is a local forwarding client for the hosted MCP service at kickoffo.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`dataset_columns`** — The columns, which of them are numeric, the row count and the provenance banner of the Kickoffo dataset.
- **`dataset_search`** — Rows of the Kickoffo dataset whose cells contain the query (case-insensitive), up to 50. Required: `query`.
- **`dataset_row`** — The rows of the Kickoffo dataset where a column equals a value exactly (case-insensitive). Required: `column`, `value`.
- **`dataset_compare`** — The rows of the Kickoffo dataset whose column is any of the given values, in the order given — for "X vs Y" questions. Required: `column`, `values`.
- **`dataset_stats`** — count, min, max, mean, median and sum of a numeric column of the Kickoffo dataset (grouping commas and currency are handled; non-numeric rows are excluded and counted). Required: `column`.
- **`dataset_top`** — The highest (or lowest) rows of the Kickoffo dataset by a numeric column — "which is the most/least X". Required: `column`.
- **`dataset_provenance`** — The source, the date it was computed, the licence and the citation for the Kickoffo dataset.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/tableprobe mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "tableprobe": {
      "command": "npx",
      "args": ["-y", "@reneturcios/tableprobe", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/tableprobe
docker run --rm ghcr.io/cloudcorprecords/tableprobe dataset_columns '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
tableprobe dataset_columns '{}'
tableprobe dataset_search '{"query":"test query"}'
tableprobe --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `TABLEPROBE_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://kickoffo.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so tableprobe sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `tableprobe error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 7 tools.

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
