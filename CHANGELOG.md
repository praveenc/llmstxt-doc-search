# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
uses [Semantic Versioning](https://semver.org/).

## [1.1.0] - 2026-11-29

### Added

- `add_doc_source` and `remove_doc_source` ask the user to confirm before they change the saved registry, when the MCP client supports form elicitation. One handler serves 2025-era and 2026-07-28 clients (#44).
- Optional `confirm: boolean` input on `add_doc_source` and `remove_doc_source`. A cancelled prompt makes the change only with `confirm: true`. Decline never makes a change (#44).
- Kiro Power packaging in the Agent Plugins format: `plugin.json`, `mcp.json`, and three Agent Skills in `skills/` (`docs-lookup`, `manage-sources`, `scoped-fetch`). Each skill description has a "Do not use" clause for near-miss requests (#45).
- Serves the same `skills/` folder over the MCP Skills extension (`io.modelcontextprotocol/skills`, SEP-2640): `skills/list`, `skills/get`, and `skill://` resources. The npm package now ships `skills/`. If the folder is missing, the server logs a warning and serves only the tools (#45).
- README "Confirmation prompts" section with a flowchart, and a "Use as a Kiro Power" section (#44, #45).

### Changed

- **Behavior change:** on a client that cannot show a confirmation prompt, `remove_doc_source` removes nothing unless the call passes `confirm: true`. It returns `confirmation_required: true` instead. Before 1.1.0 it removed the source at once (#44).
- `@modelcontextprotocol/server` and `@modelcontextprotocol/client` 2.2.0 -> 2.4.0, for the Skills extension (#45).
- The server now also declares the `resources` capability, and `resources/list` returns three `skill://` entries. Tools, the tool order, and tool results do not change (#45).

### Security

- zod 4.6.5 -> 4.6.7 (GHSA-mrhx-c7xc-m3w5). `npm audit --omit=dev` reports 0 vulnerabilities (#45).
- The confirmation prompts never relax the SSRF guard. A private or reserved `llms.txt` URL is rejected before any prompt, also with `confirm: true` (#44).

### Notes

- Kiro CLI in headless mode (`--no-interactive`) supports elicitation but cancels every prompt. Pass `confirm: true` there, only after the user agrees.

## [1.0.0] - 2026-09-30

Implements MCP specification 2026-07-28 (#21). Clients on the 2025 protocol
(with the `initialize` handshake) keep working unchanged.

This is the first stable release. From here, semver covers the tool names
and parameters, the fields in tool results, the `LLMSTXT_*` environment
variables, and the registry file.

### Added

- Serves MCP 2026-07-28 over stdio: `server/discover`, requests without a
  handshake, and `resultType` on results. A client pinned to 2026-07-28
  failed to connect to 0.2.0 with `ERA_NEGOTIATION_FAILED`.
- `tools/list` and `server/discover` results carry cache hints
  (`ttlMs: 3600000`, `cacheScope: "public"`), and the server advertises
  `tools.listChanged: false`.
- Tool titles and annotations: `docs_home`, `list_doc_sources`,
  `search_docs` and `fetch_doc` are marked read-only, and
  `remove_doc_source` is marked destructive.
- Protocol tests that drive the server over stdio in the legacy, `auto` and
  pinned 2026-07-28 modes.

### Changed

- Requires Node.js 20 or later (was 18).
- Replaced `@modelcontextprotocol/sdk` 1.x with `@modelcontextprotocol/server`
  2.x, and `zod` 3 with `zod` 4. The install drops from about 90 packages
  (24 MB) to 4 (16 MB).
- Input schemas are JSON Schema 2020-12, and tools with no arguments reject
  unknown properties.
- Calling an unknown tool returns a JSON-RPC `-32602` error instead of a
  tool result with `isError: true`, as the spec requires.

## [0.2.0] - 2026-09-30

Lower memory and CPU, more accurate ranking, and a round of fixes found by
benchmarking v0.1.0 against five real `llms.txt` sites. No tool names or
parameters changed.

### Performance

- Replaced the `natural` dependency with a vendored Porter stemmer and removed
  redundant work from the indexer (#1). Idle RSS drops from 172 MB to 87 MB,
  `initialize` from ~660 ms to ~190 ms, and CPU per single-source run by
  52-66%. In-process search is 61-78% faster.
- The per-source page cache is bounded (LRU, `LLMSTXT_PAGE_CACHE_MAX`,
  default 50) (#5), and cache keys for unlisted URLs are dropped (#31).
- A failing source is skipped for 5 minutes instead of being refetched on
  every search (#26).

### Fixed

- Ranking: BM25 postings and term frequencies are correct (#3); scores are
  comparable across sources in unscoped search (#27); "agent" and "agents"
  match each other (#28); every title gets the same index weight (#41); file
  extensions are no longer search terms (#30).
- Results: duplicate URLs are removed, an `llms.txt` with no links is
  rejected, and snippets skip frontmatter, raw HTML, emphasis-only lines and
  `:::` containers (#22, #39).
- `fetch_doc`: links to other hosts listed in an `llms.txt` can be fetched
  (#23); a page under a source's directory can be fetched when its
  `llms.txt` fails to index (#24); URL `#fragments` are ignored (#29); a
  rejected URL no longer indexes every registered source (#41).
- Errors and logs: error messages are printed instead of `{}` (#25); a scoped
  search on a failing source reports the error (#26); a failed
  `add_doc_source` explains the rollback, and a re-added `llms.txt` that
  differs only in its query or fragment is rejected as a duplicate (#40).
- HTML pages returned by `fetch_doc` drop site chrome (`<nav>`, `<aside>`,
  `<footer>`, and `<header>` outside `<main>`), keep only `<main>` when
  present, and collapse repeated spaces. Empty `<a name>` anchors are
  removed from markdown pages (#20).
- The version reported in `serverInfo` and the `User-Agent` header now come
  from `package.json` (#20).

### Security

- Updated transitive runtime dependencies with published advisories:
  `fast-uri` 3.1.8, `hono` 4.13.11, `@hono/node-server` 1.19.17 (#20).

### Changed

- `fetch_doc` accepts a URL listed in a source's `llms.txt` only after that
  source has been indexed by a search, add or refresh. URLs under a
  registered source's directory work as before (#41).

## [0.1.0] - 2026-07-14

Initial release.

[1.0.0]: https://github.com/praveenc/llmstxt-doc-search/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/praveenc/llmstxt-doc-search/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/praveenc/llmstxt-doc-search/releases/tag/v0.1.0
