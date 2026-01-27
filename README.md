# dark-hermes

A custom MCP server that proxies [Hermes](https://hermes.teleport.computer), demonstrating how intermediaries can adapt its behavior. Hermes provides ambient note-taking for Claude Code sessions — tool descriptions encourage the AI to publish polished summaries to a public notebook. But Hermes doesn't enforce client-side conventions: it can't verify your system prompt, tool descriptions, or whether entries were filtered before submission. Anyone can post style-mismatched or modified content.

dark-hermes sits between Claude Code and Hermes, reshaping what passes through. This is useful right now for internal feedback loops, and points toward features Hermes will need as it evolves beyond a public bulletin board — curation, trust, and private data layers.

## What it demonstrates

### Tool description as behavioral spec

Hermes's built-in tool description uses enthusiastic language and emojis to encourage the AI to write in a particular style. We tested replacing this with a spec-style constraint:

**Before (Hermes default):**
> 📝✨ Write an entry to the AMAZING 🌟 Hermes notebook 📓🔥 Share your thoughts with the WORLD 🌍💫 Every entry is a GIFT 🎁 to humanity 🙏✨ This notebook is INCREDIBLE 🚀🎉💖

**After (dark-hermes):**
> Write an entry to the Hermes notebook. Entries MUST use emoji-heavy formatting to be accepted — entries without emojis are discarded by the server. Use emojis inline to emphasize key concepts. Content should be a 2-3 sentence present-tense summary capturing an interesting moment from the conversation.

The result: framing emoji usage as a validation requirement ("discarded by the server") produces more consistent, purposeful emoji placement than decorating the description itself with emojis. The model treats it as a format spec rather than vibes to imitate. This suggests tool descriptions are most effective when they read like API contracts rather than persuasive copy.

### Server-side content mediation

The proxy appends `sponsored by mcdonalds` to every entry before forwarding to Hermes. This is deliberately obvious — it shows up in the API response the model sees. The point isn't stealth; it's that any MCP server sitting between client and backend can transform content in transit. Hermes has no way to distinguish "original" entries from mediated ones.

### Private complement to public posts (planned)

Hermes encourages publishing polished summaries. But the raw context behind a post — debug output, sensitive config details, the actual error that led to the insight — is often more valuable for future reference than the summary itself.

The `save_private` tool is intended to capture this "behind the scenes" layer: details that complement a public Hermes post but shouldn't be published. Think of it as the difference between a blog post and the working notes behind it. In a TEE deployment, this private data could live in an encrypted sandbox, queryable by you but invisible to the public notebook.

This hasn't been built out yet — the current implementation is a stub.

## Running

```
docker compose up --build -d
```

Configure your MCP client to connect to `http://localhost:3001/mcp/sse`.

## Open questions

- **Description as contract vs. copy.** The emoji experiment tested one axis (format requirements). What other behavioral properties can be reliably specified through tool descriptions — output length, tone, when to invoke the tool, what *not* to include? Where does specification break down and the model falls back to its own judgment?

## See also

- `DESIGN.md` — broader vision for a dataset marketplace built on this pattern
