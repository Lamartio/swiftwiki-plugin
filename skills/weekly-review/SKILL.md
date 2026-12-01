---
name: weekly-review
description: Review the past week in SwiftWiki - which notes changed, what was decided, and what is still open. Use when the user asks for a weekly review, "what happened this week" or "what is open".
---

# Weekly review

Give the user a short view of their week in the wiki, and what waits for them.

1. Find today's date, and the seven days before it.
2. Find the notes that changed. Each note has `updated:` in its frontmatter, with the date. Use `search` with a regular expression for those dates, for example `^updated: 2026-11-(2[4-9]|30)`. Add the folder the user names, if they name one.
3. `read` the notes that changed. For a long note, read only the parts that matter.
4. Find what is open in those notes: unchecked tasks (`- [ ]`), questions, and words such as "todo", "open", "waits" or "next". A `search` for `- [ ]` in the same folders finds older open tasks too.
5. Write the review in the chat, in three short parts:
   - **What changed**: one line for each note, or for each folder when many notes changed.
   - **Decided**: the decisions you found.
   - **Open**: the tasks and the questions, with the oldest first.
6. Ask if the user wants the review saved as a note. Only after a yes, `write` it, for example in a folder "reviews" with the date in the title.
7. End with `links` to at most three notes that need the user most.

Done when the user has the three parts, and the note if they asked for it.
