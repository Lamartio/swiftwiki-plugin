---
name: help
description: Say what SwiftWiki can do and which commands the plugin has, or answer a how-to question about SwiftWiki. Use when the user asks "what can SwiftWiki do?", "help", "how do I ... in SwiftWiki?".
---

# Help

1. A question about how to do something ("how do I share a note?"): call `help` with the question as the topic. Answer from its result in a few lines. If the part does not answer it, call `help` again with other words.
2. No question, only "help" or "what can you do?": call `help` with no topic, then give this list, each with the sentence the user can say:

   | Command | Say |
   |---|---|
   | `/swiftwiki:ask` | "What does my wiki say about ...?" |
   | `/swiftwiki:catch-me-up` | "Catch me up on ..." |
   | `/swiftwiki:capture` | "Jot this down: ...", "Save this link" |
   | `/swiftwiki:save-this-chat` | "Save this chat" |
   | `/swiftwiki:draw` | "Draw this as a diagram" |
   | `/swiftwiki:tool` | "Make me a diary", "Add a field to my log" |
   | `/swiftwiki:weekly-review` | "What happened this week?" |
   | `/swiftwiki:tidy-the-wiki` | "Tidy my wiki" |
   | `/swiftwiki:import-notes` | "Import my Obsidian notes" |
   | `/swiftwiki:get-started` | "Help me start" |

   A chat without the slash menu takes the sentence. In Gemini, call the skill with `@`.
3. End with one question: what does the user want to do first?

Done when the user has the answer or the list.
