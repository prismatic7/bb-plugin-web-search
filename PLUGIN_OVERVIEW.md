# Web access for every provider in the thread

BB ships no web access of its own, and each provider has a different idea of what "search" means. This plugin gives them the same two tools and the same answer format.

## Tools

`bb_web_search(query, maxResults?)` — walks a provider chain and stops at the first that answers:

- `searxng` — a SearXNG instance (metasearch), keyless and self-hosted.
- `keenable` — the local Keenable CLI's index, keyless.
- `brave` — Brave Search API, needs a key.
- `serper` — Serper (Google), needs a key.

The result block names the provider that produced it. A metasearch hit and an indexed hit are different kinds of evidence, and Keenable's results carry their acquisition date. Duplicates across providers collapse by URL.

`bb_web_extract(url, maxChars?)` — reads a page as markdown: `keenable fetch` first, then a plain HTTP fetch with scripts, styles and tags stripped. Returns the URL and title alongside the text, so a citation is possible.

## Settings

Provider order is a setting — `searxng,keenable,brave,serper` by default. A provider with no URL, no binary or no key is skipped, and the reason is logged rather than silently ignored.

## Tool names are scoped

`bb_` prefixed because Pi ships its own `web_search` and `fetch_content`; a duplicate name makes Pi refuse to start the thread.
