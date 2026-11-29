# llmstxt-doc-search

> Live, ranked search across any number of `llms.txt` documentation sites - Strands, Kiro, the AWS guides, and whatever you add at runtime.

[![npm version](https://img.shields.io/npm/v/@praveenc/llmstxt-doc-search.svg)](https://www.npmjs.com/package/@praveenc/llmstxt-doc-search)
[![MCP Registry](https://img.shields.io/badge/MCP-Registry-blue)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.praveenc%2Fllmstxt-doc-search/versions/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/praveenc/llmstxt-doc-search?include_prereleases)](https://github.com/praveenc/llmstxt-doc-search/releases)

`llmstxt-doc-search` is a Model Context Protocol (MCP) server that turns the `llms.txt` index a documentation site publishes into a fast, ranked search tool your agent can call. It indexes titles at startup, ranks queries with BM25, and fetches the full document only when you open a result - so you get current docs with almost no local storage. Built on the search engine from [`@praveenc/mcp-docs-server`](https://github.com/praveenc/mcp-docs-server), generalized to a runtime registry of sources.

It implements the [MCP 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) specification over stdio and still works with clients on the 2025 protocol, which open with an `initialize` handshake. Requires Node.js 20 or later.

---

## Why

An `llms.txt` file is a curated index of a doc site's pages, published for tools like this one to consume. They can be large - AWS Bedrock's lists roughly a thousand documents - so downloading everything is wasteful and goes stale fast.

This server takes a leaner approach:

- **Title-only index, built lazily.** On first search of a source, only the page titles are indexed. That is fast to build and tiny to hold in memory.
- **Ranked with BM25.** Queries are scored with BM25 plus Porter stemming, bigrams, and markdown-aware weighting (headers, code, and links count for more). Technical terms like `mcp`, `json`, and `stdio` are preserved rather than stemmed.
- **Content on demand.** The full markdown or HTML of a result is fetched only when you call `fetch_doc`.

The result is a good fit for broad, fast-moving reference material - the opposite tradeoff to snapshotting docs into a local vault.

---

## Installation

### Quick start (recommended)

Add the server to your MCP client configuration (Claude Desktop, Kiro, and others). It is downloaded and run on demand via `npx` - no manual build:

```json
{
  "mcpServers": {
    "llmstxt-doc-search": {
      "command": "npx",
      "args": ["-y", "@praveenc/llmstxt-doc-search"]
    }
  }
}
```

### Global install

```bash
npm install -g @praveenc/llmstxt-doc-search
```

Then point your MCP client at the installed binary:

```json
{
  "mcpServers": {
    "llmstxt-doc-search": {
      "command": "llmstxt-doc-search"
    }
  }
}
```

### Use as a Kiro Power

This repository is also a Kiro Power in the [Agent Plugins](https://agent-plugins.org/) format.
`plugin.json` describes the power, `mcp.json` starts this server with `npx`, and `skills/` holds short playbooks for looking up docs, managing sources, and fetch scope.

In the Kiro IDE, open the Powers panel, choose **Add Custom Power**, then **Import power from a repository URL**, and enter `https://github.com/praveenc/llmstxt-doc-search`.

The Kiro CLI installs a power from a catalog name or a local directory, so clone the repository first:

```bash
git clone https://github.com/praveenc/llmstxt-doc-search.git
kiro-cli powers install ./llmstxt-doc-search
```

Inside a CLI v3 chat session, `/powers install ./llmstxt-doc-search` does the same.
Remove it with `kiro-cli powers uninstall llmstxt-doc-search` or `/powers uninstall llmstxt-doc-search`.

A custom agent loads installed powers when its config sets `includePowers: true`.
For example, `.kiro/agents/docs.md`:

```markdown
---
name: docs
description: Answers questions from live llms.txt documentation
includePowers: true
---

Look up documentation before answering, and cite the doc URL.
```

Start it with `kiro-cli chat --v3 --agent docs`.

In Kiro CLI 3.6.2, an agent may list this power's skills but none of its tools when it is the only installed power.
If you see that, install a second power, for example [fetchv2](https://github.com/praveenc/fetchv2-mcp-server), and the tools show.
In headless mode (`--no-interactive`), allow the power's tools with `--trust-all-tools`; `--trust-tools` does not match power tools in this version.

### Skills over MCP

The server also serves the same `skills/` folder through the MCP Skills extension (`io.modelcontextprotocol/skills`, SEP-2640).
Clients that support the extension can list the skills and read each `SKILL.md` as a `skill://` resource, while other clients see only the tools.

---

## Quick start

Once the server is connected, the typical flow is three calls:

1. **`docs_home()`** - orient yourself: see the registered sources and how to search and fetch.
2. **`search_docs("prompt caching", "aws-bedrock-userguide")`** - rank matching docs. Omit the source to search everything.
3. **`fetch_doc(url)`** - read the full content of a result you like.

Add your own source at any time and it is indexed immediately and persisted for future runs:

```
add_doc_source("langgraph", "https://langchain-ai.github.io/langgraph/llms.txt")
```

---

## Tools

| Tool | Purpose |
|------|---------|
| `docs_home()` | Orientation: registered sources plus how to search and fetch. Call this first. |
| `list_doc_sources()` | List sources with their `llms.txt` URL and index status, including the last index error for a failing source. |
| `search_docs(query, source?, k?)` | BM25 search. Omit `source` to search all, or scope to one. Returns ranked `{source, url, title, score, snippet}`, where `score` (0-1) is comparable across sources. `k` defaults to 5 (max 50). |
| `fetch_doc(url)` | Fetch the full content of a result URL. The URL must be under the `llms.txt` directory of a registered source, or listed in the `llms.txt` of a source that has been indexed (by a search, add, or refresh). |
| `add_doc_source(name, llms_txt_url, confirm?)` | Register and index a new `llms.txt` source at runtime. Persisted. Rejected if that `llms.txt` is already registered or contains no links. Asks you to confirm first (see [Confirmation prompts](#confirmation-prompts)). |
| `remove_doc_source(name, confirm?)` | Remove a registered source. Asks you to confirm first, or needs `confirm: true` (see [Confirmation prompts](#confirmation-prompts)). |
| `refresh_doc_source(name)` | Re-index a source to pick up new or changed docs. A source whose `llms.txt` fails to index is skipped for 5 minutes; this retries it immediately. |

`docs_home`, `list_doc_sources`, `search_docs`, and `fetch_doc` are annotated read-only, so a client can approve them without prompting. `add_doc_source`, `remove_doc_source`, and `refresh_doc_source` change the persisted registry, and `remove_doc_source` is annotated destructive. The tool list is fixed, so it is advertised as cacheable for one hour.

### Confirmation prompts

`add_doc_source` and `remove_doc_source` change the saved registry, so they confirm the change first.

- A client that can show a form asks the user. Accept makes the change, and decline makes none.
- If the prompt is cancelled, the change happens only when the call passes `confirm: true`.
  Kiro CLI in headless mode (`kiro-cli chat --no-interactive`) cancels every prompt, so it needs `confirm: true`.
- A client that cannot show a form adds a source directly.
  It removes a source only with `confirm: true`; otherwise the result is `confirmation_required: true` and nothing is removed.
- The name, URL, and duplicate checks run before any prompt, so you are never asked about a change that would fail.

An agent should pass `confirm: true` only after the user agrees in chat.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/praveenc/llmstxt-doc-search/main/docs/diagrams/source-confirmation-dark.svg">
  <img src="https://raw.githubusercontent.com/praveenc/llmstxt-doc-search/main/docs/diagrams/source-confirmation-light.svg" width="620" alt="Flowchart: add_doc_source and remove_doc_source reject bad input without a prompt. A client that can show a form asks the user: accept changes the registry, decline makes no change, and cancel changes it only with confirm true. A client without forms adds directly, and removes only with confirm true; otherwise it returns confirmation_required.">
</picture>

### Default sources

Seeded into the registry on first run:

`strands`, `kiro`, `aws-bedrock-userguide`, `aws-agentic-ai-lens`, `aws-bedrock-agentcore-devguide`, `mcp`.

The registry is persisted at `~/.config/llmstxt-doc-search/sources.json` (override with `LLMSTXT_REGISTRY_PATH`). Anything you add, remove, or refresh at runtime is saved there.

---

## Configuration

All configuration is via environment variables; none are required.

| Variable | Default | Meaning |
|----------|---------|---------|
| `LLMSTXT_REGISTRY_PATH` | `~/.config/llmstxt-doc-search/sources.json` | Where the source registry is persisted. |
| `LLMSTXT_SNIPPET_HYDRATE_MAX` | `5` | How many top hits to fetch when building result snippets. |
| `LLMSTXT_PAGE_CACHE_MAX` | `50` | Max fetched pages kept in memory per source (LRU); least-recently-used pages are evicted past this. `0` disables the cap. |
| `LLMSTXT_LOG_LEVEL` | `info` | Log verbosity: `debug`, `info`, `warn`, or `error`. Logs go to stderr only. |

---

## Testing with MCP Inspector

```bash
npx @modelcontextprotocol/inspector npx -y @praveenc/llmstxt-doc-search
```

The Inspector can connect in either protocol era; see [Protocol eras](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/protocol-eras.md).

---

## Development

Clone the repository for local work (Node.js 20 or later):

```bash
git clone https://github.com/praveenc/llmstxt-doc-search.git
cd llmstxt-doc-search
npm install
```

### Commands

```bash
npm run dev         # run from source with tsx (no build)
npm test            # offline unit and protocol tests
npm run typecheck   # type-check without emitting
npm run build       # compile to dist/
npm run inspect:dev # MCP Inspector against the source
```

### Local MCP client config (development)

Point your client at a source checkout instead of the published package:

```json
{
  "mcpServers": {
    "llmstxt-doc-search": {
      "command": "npx",
      "args": ["tsx", "/ABS/PATH/llmstxt-doc-search/src/index.ts"]
    }
  }
}
```

Or, after `npm run build`, at the compiled entry point:

```json
{
  "mcpServers": {
    "llmstxt-doc-search": {
      "command": "node",
      "args": ["/ABS/PATH/llmstxt-doc-search/dist/index.js"]
    }
  }
}
```

### Diagrams

The flowchart in this README is `docs/diagrams/source-confirmation.mmd`, rendered with [Pele](https://pele.run) 1.10.0.
After you edit the `.mmd` file, render it again to `source-confirmation-light.svg` and `source-confirmation-dark.svg` with the styles in `docs/diagrams/theme.css`, and commit all three files.

---

## Architecture

```text
src/
├── index.ts              # Tool registration and the stdio entry point (serves 2026-07-28 and 2025-era clients)
├── config.ts             # Defaults and environment configuration
├── skills.ts             # Serves skills/ over the MCP Skills extension
├── tools/
│   └── docs.ts           # search_docs, fetch_doc, and source management
└── utils/
    ├── doc-fetcher.ts    # HTTP fetching, redirect handling, HTML parsing
    ├── indexer.ts        # BM25 search index
    ├── registry.ts       # Persisted source registry
    ├── store.ts          # In-memory document store
    ├── text-processor.ts # Tokenization and snippet helpers
    ├── url-validator.ts   # SSRF guard and URL validation
    ├── stopwords.ts      # Stop-word list
    └── logger.ts         # Logging utilities
skills/                   # Agent Skills playbooks (Kiro Power and MCP Skills extension)
plugin.json, mcp.json     # Kiro Power manifest and MCP server config
```

---

## Search algorithm

Ranking uses BM25 (Best Matching 25) with several enhancements:

- **Porter stemming** matches word variants (for example, `running` and `run`).
- **Bigrams** capture phrase matches (for example, `prompt caching`).
- **Weighted scoring** boosts title matches (3-8x), headers (4x), code blocks (2x), and link text (2x).
- **Domain-term preservation** keeps technical terms like `mcp`, `json`, and `stdio` unstemmed so they match exactly.

---

## Security

This server fetches user-supplied URLs at runtime, so its SSRF surface is guarded in depth:

- **Scoped fetches.** `fetch_doc` only retrieves URLs that a registered source's `llms.txt` lists exactly, or that sit under that source's origin and path prefix (matched on a path boundary rather than a raw string prefix). There is no arbitrary fetch.
- **Scheme allow-list.** Non-`http(s)` schemes are rejected.
- **Range-based address blocking.** Private and reserved destinations are blocked using IP range classification (`ipaddr.js`), covering decimal, octal, and hex IPv4, IPv4-mapped IPv6, loopback, link-local, unique-local, carrier-grade NAT, and other reserved ranges - not just a hostname regex.
- **Connection-time validation.** The resolved IP is checked at connection time via a custom DNS lookup, closing DNS-rebinding, and every redirect hop is re-validated.
- **Bounded responses.** Response bodies are capped at 10 MB to limit memory and regular-expression (ReDoS) exposure.
- **Confirmation does not widen fetch policy.** The confirmation prompts on `add_doc_source` and `remove_doc_source` only gate registry changes. They never relax the SSRF guard: a private or reserved `llms.txt` URL is still rejected before any prompt.

Runtime dependencies report zero known vulnerabilities.

---

## License

[MIT](LICENSE) - Copyright (c) 2026 Praveen Chamarthi

---

## Contributing

Contributions are welcome. If you find a bug or have an idea:

1. Open an issue describing the problem or proposal.
2. For code changes, fork the repo and create a feature branch.
3. Keep changes focused, add or update tests, and make sure `npm test`, `npm run typecheck`, and `npm run build` all pass.
4. Open a pull request against `main` with a clear description of what changed and why.

Commit messages follow the [Conventional Commits](https://www.conventionalcommits.org/) style.

---

## Support

- **Questions and ideas:** open a [GitHub issue](https://github.com/praveenc/llmstxt-doc-search/issues).
- **Bugs:** please include your MCP client, the tool call you made, and any relevant logs (set `LLMSTXT_LOG_LEVEL=debug` for more detail).
- **Security issues:** open an issue marked as security-sensitive, or contact the maintainer directly rather than posting exploit details publicly.

---

<div align="center">
  <sub>Built for the MCP community ❤️</sub>
</div>
