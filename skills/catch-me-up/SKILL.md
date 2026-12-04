---
name: catch-me-up
description: Catch the user up on a project, folder or topic in SwiftWiki - where it stands, what was decided and what is open. Use when the user says "catch me up on X", "where are we with X" or "load X before we start".
---

# Catch me up

A short view of one topic, from its notes.

1. Find the topic. When the user names a folder, `list` it. Else `search` for the name, and pick the folder or the notes that are about it. Ask only when two places fit equally.
2. `read` the `index.md` of the folder first, then the notes, the newest first (`updated:` in the frontmatter). For a long note, read with section "?" first, then the parts that matter.
3. Write it in the chat, in three short parts:
   - **Where it stands**: two to four lines.
   - **Decided**: the decisions, with the date when the note has one.
   - **Open**: unchecked tasks (`- [ ]`), questions, and what waits, the most urgent first.
4. When the user wants to work on the topic next, keep what you read in mind for the rest of the chat. Do not read it all again.
5. End with `show` or `links` for at most three notes that matter most now.

Done when the user has the three parts.
