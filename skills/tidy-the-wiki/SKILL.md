---
name: tidy-the-wiki
description: Find what is untidy in a SwiftWiki - notes with no description, notes that nothing links to, duplicates, an index.md that is out of date - and fix it after the user agrees. Use when the user asks to tidy, clean up or organise the wiki or a folder.
---

# Tidy the wiki

First a proposal, then the changes. Change nothing before the user says yes.

## 1. Look

Work on the folder the user names, or on the whole wiki.

1. Call `list` on the folder, with a depth that shows all of it. Its outline gives each note with its one-line description.
2. Find these problems:
   - **No description**: a note with no one-line description in the outline.
   - **No links to it**: a note that no other note links to. Use `search` for its file name (for example `roadmap.md`). An `index.md` and a note at the top of the wiki do not count.
   - **Duplicates**: two notes about the same thing, by their titles and descriptions. Use `read` on both to be sure.
   - **An old index.md**: an `index.md` that does not list the notes and the folders that are in its folder now, or lists ones that are gone.
   - **The inbox**: the items in `inbox.md` at the top of the wiki, from capture. For each, the note or the folder where it belongs.
3. Stop at about 20 problems. Say that there are more, if there are.

## 2. Propose

Give one list, grouped by the kinds above. For each item, say what you will do in one line:

- the description you will add,
- the note that will get a link to it,
- which duplicate goes into which, and what text moves,
- the lines that the index.md gets or loses,
- where each inbox item goes. A moved item leaves the inbox.

Ask: "Do all of these, some of them, or none?" Wait for the answer.

## 3. Change

Do only the items the user said yes to.

- A description or a link: `edit`.
- Duplicates: move the text into one note with `edit`, then remove the other with `delete`. Fix the links that the result of `delete` lists.
- A note in the wrong folder: `move`. It changes the links for you.
- Many notes at once: `write_batch`.

## 4. Report

Say what changed, in a short list, and what you did not change. End with `links` to at most three places that changed most.

Done when each item the user said yes to is changed, and the user has the report.
