---
name: import-notes
description: Move notes from Obsidian or Notion into SwiftWiki with an export zip, and say honestly what does not carry over. Use when the user wants to bring notes in from Obsidian, Notion or another notes app.
---

# Import notes from Obsidian or Notion

## 1. Get the archive

- **Obsidian**: the vault is a folder of markdown files. Zip the vault folder.
- **Notion**: Settings, Export, format "Markdown & CSV". A whole workspace comes as a link by email.
- An archive has at most 64 MB. Import a big one in parts.

Ask in which folder the notes go, for example "obsidian" or "notion". Only the owner of the space can import.

## 2. Dry run

1. Call `import` with that folder. It gives a link for one upload.
2. The archive goes to that link with an HTTP PUT. If you can run code and have the file, upload it. Else give the user the link, an https URL of the form `https://swiftwiki.ai/api/transfer/...`, and the command `curl -T vault.zip "https://swiftwiki.ai/api/transfer/..."` with that exact link in place of the dots.
3. The answer of the upload is a dry run report. Nothing has changed yet.
4. Tell the user what the report says: how many notes and files, and each conflict. For a conflict, `import_diff` shows both texts.

## 3. Say what does not carry over

Tell the user before they apply. Do not say that the notes come in "as they are".

From Obsidian:
- Notes, folders and files come in. Hidden folders such as `.obsidian` are left out.
- `[[wiki links]]` and `[[Note|alias]]` stay as text. They are not links.
- Embeds such as `![[pic.png]]` and `![[Note#heading]]` stay as text.
- `==highlight==`, `%%comment%%` and callouts (`> [!note]`) show as they are written.
- Tags are text. There is no tag view.

From Notion:
- Pages, folders and files come in, and the links between pages work.
- The ID of Notion stays in each name, for example "Home 1a2b3c…".
- Pictures in a page do not show in the page.
- The properties of a database row are lines of text at the top, not fields.
- A callout shows its text without the box.
- A database is a CSV file, not a table.

## 4. Apply

After the user says yes, call `import_apply` with the import_id. Use skip, take_file or path for the items the user chose.

## 5. After

Offer to fix the worst of it, one step at a time and only after a yes:
- Obsidian: turn `[[wiki links]]` into links like `[Note](./note.md)` with `edit`, folder by folder.
- Notion: give notes a name without the ID with `move` (it changes the links too).

End with `links` to the new folder.

Done when the notes are in, and the user knows what did not carry over.
