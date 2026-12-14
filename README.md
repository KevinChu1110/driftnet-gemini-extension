# driftnet — Gemini CLI extension

Use your [driftnet](https://driftnetapp.com) collection from Gemini CLI:
search the links you saved from group chats, read an item in full, list
recent saves, and save new links. One collection, every AI assistant
you use can read it.

## Requirements

- A driftnet subscription at **Lite or above** (US$1.99/month).
  Subscriptions are not open yet — driftnet is still in development.
  This extension is published ahead of launch so it's ready when they
  are; until then the tools will return an upgrade error.
- **AI access enabled** in driftnet. It's opt-in, off by default, and
  revocable at any time (revoking deletes the shared index and revokes
  access tokens). Your private notes are never shared — only titles,
  URLs, summaries, tags, and snippets of items you saved.

## Install

```bash
gemini extensions install https://github.com/KevinChu1110/driftnet-gemini-extension
```

Then start Gemini CLI and sign in (OAuth in your browser, no API key
to paste):

```
/mcp auth driftnet
```

## Use

Ask things like:

- "Search my driftnet collection for the local-first article"
- "What did I save this week?"
- "Save this link to driftnet: https://…"

Tools provided by the hosted driftnet MCP server
(`https://driftnet-pro.vercel.app/mcp`, Streamable HTTP, OAuth 2.1
with dynamic client registration):

| Tool | What it does |
| --- | --- |
| `search_collection` | Find saved items by keyword |
| `get_item` | Read one item in full |
| `list_recent` | Your most recent saves |
| `save_link` | Save a link into your collection (write) |

## Privacy

The extension itself stores no credentials and runs no local code; it
only declares the remote MCP server and the context instructions in
`GEMINI.md`. What the server can see is exactly the AI-access index
described above. Details: <https://driftnetapp.com/privacy/>

## Links

- Website & docs: <https://driftnetapp.com/docs/>
- Open-source core: <https://github.com/KevinChu1110/driftnet>

## License

MIT
