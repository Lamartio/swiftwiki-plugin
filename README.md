# SwiftWiki plugin

[SwiftWiki](https://swiftwiki.ai) is a wiki you keep up to date through your chats. This plugin gives Claude, ChatGPT, Grok and Gemini CLI the SwiftWiki connector (`https://swiftwiki.ai/mcp`) and a few skills. In Claude they show in the `/` menu as `/swiftwiki:<skill>`:

| Skill | What it does |
|---|---|
| `help` | What SwiftWiki can do, the commands, and answers to how-to questions |
| `get-started` | Names your space and writes your first note with you |
| `ask` | Answers a question only from your notes, with links, and says when the wiki does not know |
| `catch-me-up` | Where a project or topic stands, what was decided, and what is open |
| `capture` | Puts a thought, a task or a link in the wiki at once; a link becomes a note with its source |
| `tool` | Makes or changes a tool of your own: a diary, a log, a list |
| `draw` | Draws the chat or a note as a chart, a diagram, a timeline, a mind map or slides |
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

## Install in Gemini CLI

```
gemini extensions install https://github.com/Lamartio/swiftwiki-plugin
```

Then sign in with `/mcp auth swiftwiki`. The skills come with it.

## Without the plugin

Add the connector `https://swiftwiki.ai/mcp` in Claude, ChatGPT or Grok. The tools work on each plan. See [swiftwiki.ai](https://swiftwiki.ai).

## What is here

- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` and `.mcp.json`: the plugin and the marketplace for Claude.
- `plugin.json` and `mcp.json`: the same plugin in the Agent Plugins format, for ChatGPT and Codex. The ChatGPT ZIP adds the OAuth sign-in to `mcp.json`; the copy here has none, as the Claude directory refuses it.
- `gemini-extension.json`: the extension for Gemini CLI, with the same server and the same skills.
- `skills/`: one folder with a `SKILL.md` for each skill.

Each release of SwiftWiki writes its version into both `plugin.json` files and `gemini-extension.json` here, with a tag.

## Licence

MIT, see [LICENSE](./LICENSE).
