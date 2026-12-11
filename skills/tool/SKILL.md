---
name: tool
description: Make a tool of your own in SwiftWiki, or change one - a diary, a log, a list of ideas, a reading list. Use when the user says "make me a diary", "add a field to my log", "change my tool" or "I want a quick way to add X".
---

# Make or change a tool of your own

A tool of your own is a fixed way to add things to a note. It lives in the frontmatter of the note or the folder.

1. Call `tools`. Its result lists the tools that exist, and the format of a tool in the frontmatter: use it as a reference for the fields.
2. Is there a tool for this already? Then this is a change. Else it is a new tool.
3. Ask only what you cannot guess, at most three questions: what goes in an entry, which fields (a mood from 1 to 5, a rating, a tag), and for a diary or a log the time zone. Keep the user's own words in an entry, unless they ask otherwise.
4. A new tool: make the note with `write`, with the tool in its frontmatter. A change: `read` the note first, then change only the tool in the frontmatter with `edit`. A tool that runs a script: write the script in the format that `tools` shows.
5. Try it once with `use` and a real entry the user gives, or a sample that you remove again.
6. Tell the user the name of the tool and one sentence to use it, for example "Diary: the bank said yes." To see the tool in the tool list of the chat app, they refresh the connector (in Claude: Customize, Connectors, SwiftWiki, the ... menu, Refresh tools list).

Done when the tool works and the user knows how to call it.
