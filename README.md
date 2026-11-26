# @pipeworx/denmark-speeches

Who said what in the Danish Parliament (Folketing) chamber, searchable: 398,610 speeches from 947 sittings, 7 October 2014 to 7 June 2022, with speaker, party, date, agenda item, bill or debate number, and the Folketing actor id of the speaker so results join to `folketinget-dk` and `dk_resolve_person`.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 2051+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `dk_speeches_by_member(member | actor_id, from?, to?, include_chair?, limit?, offset?)` — one member's speeches, newest first, each with party, agenda item, `case_ref` (e.g. `L 71`), a link to the Folketing case page, word count and the opening of the speech. A name that matches nobody returns `found: false` with the nearest names.
- `dk_speeches_in_debate(case? , session?, date?, limit?, max_chars?)` — every speech in one debate: a bill, motion or debate number (`L 71`, `B 12`, `F 57`; numbers restart each session, so pass `session` such as `20211`) and/or a sitting date. With a case it also looks up the Folketing's own case id.
- `dk_speeches_search(query, member?, actor_id?, party?, from_year?, to_year?, limit?)` — full-text search in Danish (stemmed), ranked by relevance, with the total number of matching speeches and an excerpt around the match.
- `dk_speech_get(speech_id)` — one speech in full, with the speaker's party, birth date, ministerial terms and actor id.

## Auth

Keyless.

## Data sources

- Folketinget (the Danish Parliament), chamber records (Hansard), as compiled and encoded by the CLARIN ParlaMint project, ParlaMint-DK 4.0. Licence: Creative Commons Attribution 4.0 International; every response carries the attribution.
- Folketinget open data, for the optional case id lookup in `dk_speeches_in_debate`.

## Coverage, and why it stops in June 2022

The Folketing's own record site answers every request from this infrastructure with a bot challenge, and its open data service carries documents and votes but not the speech text. ParlaMint-DK is the published, openly licensed text of the same record, and its latest edition (5.0, 2025) ends on the same day as this one, 7 June 2022. Every response states its `coverage` and `data_as_of`. Speeches after that date are not available here.

## Notes

- Text is Danish exactly as the corpus gives it. Transcriber comments are left out.
- `actor_id` is matched to the Folketing's open data by date of birth and name; 373 of 383 speakers are matched. Unmatched speakers have `actor_id: null`.
- Speakers are public officials speaking in a public chamber; names and speech text are served. No addresses or other personal details are held.
- `official_case_page` is built from the session and the bill or debate number; it points at the Folketing's case page and was not fetched, because the site is behind the bot challenge.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "denmark-speeches": {
      "url": "https://gateway.pipeworx.io/denmark-speeches/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/denmark-speeches/mcp` returns the tools in the table
above **plus the shared Pipeworx meta-tools** — `ask_pipeworx`,
`discover_tools`, `search_within`, `remember`/`recall` and the rest of the
gateway-wide set. So the tool count you see is larger than this table: a
single-pack endpoint currently lists roughly 30 shared tools alongside the
pack's own. The connection's `initialize` response states its exact scope, and
is the authoritative answer for a given day.

This is deliberate, not multiplexing by accident. The meta-tools are what let a
scoped connection answer a question this pack does not cover — via
`ask_pipeworx`, which routes across the whole catalog — without you adding a
second MCP server. There is currently no way to mount a pack endpoint without
them; if the extra schemas cost you more context than the routing is worth,
connect to the full gateway once rather than to several pack endpoints.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 2051+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one.

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/dk_speeches_by_member \
  -H 'Content-Type: application/json' \
  -d '{"member":"Mette Frederiksen","include_chair":false,"limit":5}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/dk_speeches_by_member`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-denmark-speeches` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/denmark-speeches/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "denmark-speeches": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-denmark-speeches"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Denmark Speeches data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
