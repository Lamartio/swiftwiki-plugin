---
name: ask
description: Answer a question only from the notes in SwiftWiki, with links to the places, and say so when the wiki does not know. Use when the user asks "what does my wiki say about X", "ask my wiki" or "did I write down X".
---

# Ask the wiki

Answer from the notes, not from what you know yourself.

1. Find the places:
   - `search` for the key words of the question, and for other words with the same meaning.
   - `list` the folders that look right, to see notes that search does not find by their words.
2. `read` the notes that match. For a long note, read with section "?" first, then only the parts that matter.
3. Answer in a few lines. Each fact comes from a note you read. When notes do not agree, say which says what, and which is newer (`updated:` in the frontmatter).
4. When the notes do not answer the question, say so plainly: "Your wiki does not say." You may add what you know yourself, but mark it as yours, not the wiki's. Offer to save the answer as a note.
5. End with `show` or `links` for the one to three places the answer came from.

Done when the user has the answer and the places, or knows that the wiki does not have it.
