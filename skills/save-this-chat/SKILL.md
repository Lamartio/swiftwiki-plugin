---
name: save-this-chat
description: Save what was found or decided in this chat into SwiftWiki notes, in the right places, and extend a note where one already exists. Use when the user says "save this", "save this chat" or "put this in my wiki".
---

# Save this chat

Save the result of the chat, not the chat itself. Keep facts, decisions, steps, lists and open questions. Leave out the back and forth.

1. Read the chat again, and make a short list of the things that are worth keeping. Group them by topic.
2. For each topic, find where it goes:
   - `search` for its key words, and `list` the folders that look right.
   - When a note on the topic exists, `read` it. Plan to extend it, not to make a second note.
3. Tell the user the plan in a short list: for each topic, the note and the folder, and "new" or "add to". Ask if that is right. Skip this question when there is only one topic and its place is clear.
4. Write:
   - New note: `write`, with a title, a folder and a one-line description.
   - Add to a note: `edit`, with an action on a section (append, or replace to update it). Do not repeat what the note already says.
   - Many notes: `write_batch`.
   - Link the new notes from a note that already is about the topic, or from the `index.md` of the folder.
5. Say in one or two lines what you saved and where. End with `links` to the notes.

Done when each topic from step 1 is in a note, and the user knows where.
