<p align="center">
  <a href="https://aiddicted.to/"><img src="https://aiddicted.to/wp-content/uploads/2026/12/aiddicted-share-default.png" alt="aiddicted.to, your daily dose of AI" width="720"></a>
</p>

# Get good at AI, one short lesson a day

[aiddicted.to](https://aiddicted.to/) is for everyday people who want to use AI well. Each lesson is called a **Dose**. It answers one concrete question with a super-short version, the steps, a ready-to-copy prompt and a quick FAQ.

Every Dose is free to read, without an account. There are four levels and nine languages.

| Pick your level | |
| --- | --- |
| [Total Noob](https://aiddicted.to/level/total-noob/) | Zero jargon, we start at hello. |
| [Curious Clicker](https://aiddicted.to/level/curious-clicker/) | You had a few chats with a bot and want tricks. |
| [Prompt Junkie](https://aiddicted.to/level/prompt-junkie/) | You use AI daily. Workflows and power moves. |
| [Full-Blown Aiddict](https://aiddicted.to/level/full-blown-aiddict/) | APIs, models, agents and deep dives. |

## Use it inside your own AI app

The free connector is a remote MCP server. It needs no account and no key, and it only reads public content.

```
https://aiddicted.to/mcp
```

**Claude Code**

```
claude mcp add --transport http aiddicted https://aiddicted.to/mcp
```

**Apps with a JSON config, such as Cursor**

```json
{
  "mcpServers": {
    "aiddicted": { "url": "https://aiddicted.to/mcp" }
  }
}
```

Then ask your assistant things like:

- "Find me a Dose about writing better emails and do it with me."
- "Check this prompt and tell me what is missing."
- "Compare two AI tools for me."
- "What is new in AI today?"

In the official MCP Registry it is listed as `to.aiddicted/aiddicted`. [How to connect AI to your apps](https://aiddicted.to/dose/connect-ai-to-your-apps-with-mcp/) explains the idea in plain words.

## Also on the site

- [AI tools directory](https://aiddicted.to/tools/)
- [AI price tracker](https://aiddicted.to/price-tracker/)
- [Daily AI news](https://aiddicted.to/news/) in plain words
- [Prompt Checker](https://aiddicted.to/prompt-checker/)

Questions or a mistake to report? See [aiddicted.to/about](https://aiddicted.to/about/).
