---
name: draw
description: Draw the chat or a note in SwiftWiki as a chart, a diagram, a timeline, a mind map or slides, save it in a note and show it. Use when the user says "draw this", "make a diagram of", "chart this" or "make slides of".
---

# Draw

1. Find what to draw: the chat, a note the user names (`read` it), or numbers in a table.
2. Pick the kind, unless the user named one: numbers make a chart, steps or parts a diagram, dates a timeline, ideas a mind map, a talk slides.
3. Call `draw` with that kind. Its result has the guide: follow it for the block.
4. Put the block in a note. When the drawing is about a note, add it to that note with `edit`, under a heading that says what it shows. Else `write` a new note in the folder of the topic, with a one-line description.
5. `show` the place, so the user sees the drawing.
6. Ask if anything should change. Change the block with `edit`, and `show` it again.

Done when the drawing is in a note and the user has seen it.
