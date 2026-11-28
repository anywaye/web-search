# Changelog

## 0.1.1 (2026-11-29)

### Fixed
- `auto` chain no longer trusts well-formed but irrelevant SERPs: search
  engines under soft-block (Bing serving random unrelated results with HTTP
  200 for bot-flagged IPs) are detected by a lexical relevance gate,
  skipped, and never served or cached (`looks_relevant` in `search.py`).
- Rebalanced `PREFERRED_ORDER`: tavily and the ddgs backends first; the
  bing_html/bing_rss and ddg_html/ddg_lite scrapers demoted — they were the
  ones soft-blocked or emptied from the deployment IP.

## 0.1.0 (2026-11-26)

### Features
- Initial release of `web-search`, forked from isyuricunha/mcp-prism-search.
- Multi-provider aggregated search: bing_html, ddg_html, ddgs (bing/brave/yahoo/yandex), 4get, mwmbl, freeserp, keenable, searxng, wikipedia, hackernews.
- Automatic fallback chain (provider="auto") plus provider="all" fan-out with merge.
- Domain controls: blocked/allowed/preferred domains.
- TTL caching with stats/prune/clear tools.
- web_fetch tool (SSRF-safe fetch with clean extraction).
- ddg_deep_search (search + fetch top pages concurrently).
- Vertical search (wikipedia, hackernews).
- Injection defense: invisible-char stripping + suspicious-pattern detection + <untrusted_content> wrapping on fetched content.
- stdio MCP by default (MCP_TRANSPORT=http for remote).
- Keyless out of the box; keyed providers (Tavily, Exa, Brave, You.com, Serper, Jina) via env vars, skipped when absent.

### Notes
- Not published to PyPI (web-search name likely taken); install via curl installer or pip install git+https://github.com/anywaye/web-search.
