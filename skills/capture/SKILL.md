---
name: capture
description: Put a thought, a task or a link into SwiftWiki at once, without deciding where it goes - a link to a web page or a video becomes a note with its source. Use when the user says "jot this down", "remember this", "capture this" or "save this link".
---

# Capture

Fast first. Sorting comes later, with tidy-the-wiki.

## A thought or a task

1. Add it to `inbox.md` at the top of the wiki, with `edit`: action append, under a heading for today (for example "2026-12-04"). Make the heading when it is not there. When `inbox.md` does not exist, make it with `write` and the description "Things captured, to sort later".
2. Keep the user's own words. Fix only typing errors. A task becomes `- [ ] ...`.
3. Say in one line that it is in the inbox. Do not ask where it goes.

## A link

1. Read the page with a web tool of your chat, if you have one. If you cannot open it, ask the user to paste the text, or save only the link and their words.
2. Find a place: `search` for its topic. When a folder is clearly about it, the note goes there. Else it goes to the top of the wiki.
3. `write` a note: the title of the page as the title, a one-line description, the link as `source:` in the frontmatter, then a short summary, the key points, and for a video the key moments with their times.
4. Add a line to `inbox.md` (as above) with a link to the new note, so tidy-the-wiki can sort it.
5. End with `show` for the new note.

Done when the thought or the link is in the wiki, and the user knows it.
