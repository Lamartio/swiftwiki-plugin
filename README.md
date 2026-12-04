# SwiftWiki plugin

[SwiftWiki](https://swiftwiki.ai) is a wiki you keep up to date through your chats. This plugin gives Claude, ChatGPT and Grok the SwiftWiki connector (`https://swiftwiki.ai/mcp`) and a few skills:

| Skill | What it does |
|---|---|
| `get-started` | Names your space and writes your first note with you |
| `tidy-the-wiki` | Finds notes with no description, notes nothing links to, duplicates and old index pages, and fixes them after you say yes |
| `save-this-chat` | Saves what a chat found into notes, in the right places |
| `weekly-review` | What changed this week, what was decided, and what is open |
| `import-notes` | Brings notes in from Obsidian or Notion, and says what does not carry over |

## Install in Claude Code

```
/plugin marketplace add Lamartio/swiftwiki-plugin
/plugin install swiftwiki@swiftwiki
```

The first call to a SwiftWiki tool asks you to sign in.

## Without the plugin

Add the connector `https://swiftwiki.ai/mcp` in Claude, ChatGPT or Grok. The tools work on each plan. See [swiftwiki.ai](https://swiftwiki.ai).

## What is here

- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` and `.mcp.json`: the plugin and the marketplace for Claude.
- `plugin.json` and `mcp.json`: the same plugin in the Agent Plugins format, for ChatGPT and Codex. The ChatGPT ZIP adds the OAuth sign-in to `mcp.json`; the copy here has none, as the Claude directory refuses it.
- `skills/`: one folder with a `SKILL.md` for each skill.
- `assets/`: the icon.

Each release of SwiftWiki writes its version into both `plugin.json` files here, with a tag.

## Licence

MIT, see [LICENSE](./LICENSE).
