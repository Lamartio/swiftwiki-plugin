---
name: get-started
description: Set up SwiftWiki for a new user - name their space and write their first note together. Use right after SwiftWiki is connected, or when the user asks how to start.
---

# Get started with SwiftWiki

Help a new user to get a space with a name and a first note that is useful to them. Keep it short: two or three questions, not a tour.

1. Call `space`. It gives the name of the space and its handle (the name in the URL).
2. Call `list` with no folder. A new space has few notes or none. If it already has notes of the user, tell them in one line what is there, and skip to step 5.
3. Ask the user what the wiki is for, in their own words: for example "my recipes", "notes for my studies", "the family plans". One question.
4. If the space still has its default name, propose a name from their answer. Change it with `rename_space` only after the user says yes.
5. Propose one first note that fits their answer: a title, a folder, and three or four lines of content. Ask for things that they know now, for example their first three recipes. Do not fill the note with filler text.
6. After a yes, write the note with `write` (a title, a folder, and a one-line description in the frontmatter). Then call `show` on the note, so the user sees it.
7. End with two or three things they can say next, in their own words. For example: "Save this chat in my wiki", "Add a recipe for pancakes", "What is in my wiki?".

Done when the space has the name the user wants and one note that they asked for.
