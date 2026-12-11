---
name: draw
description: Draw the chat or a note in SwiftWiki as a chart, a diagram, a timeline or a mind map, save it in a note and show it. Use when the user says "draw this", "make a diagram of" or "chart this". For slides, use the skill slides.
---

# Draw

1. Find what to draw: the chat, a note the user names (`read` it), or numbers in a table.
2. Pick the kind, unless the user named one: numbers make a chart, dates a timeline, ideas a mind map. For a talk or slides, use the skill slides. Steps or parts make a diagram; pick the diagram that fits:
   - steps with questions: a flowchart
   - steps by who does them: a process with lanes (swimlane)
   - people and who they report to: an org chart; other things in levels: a tree
   - machines, services and how they connect: a network
   - tasks with lengths and an order: a PERT chart (work out the critical path)
   - tables and their keys: a data model
   - who sends what to whom, in order: a sequence
3. Call `draw`. Its result is a format reference: the syntax of the block, and a template for each of these diagrams. Start from the template that fits.
4. Put the block in a note. When the drawing is about a note, add it to that note with `edit`, under a heading that says what it shows. Else `write` a new note in the folder of the topic, with a one-line description.
5. `show` the place, so the user sees the drawing.
6. Ask if anything should change. Change the block with `edit`, and `show` it again.

Done when the drawing is in a note and the user has seen it.
