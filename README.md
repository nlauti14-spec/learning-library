# Learning Library

A personal study app: a daily seven-clue quiz drawn from everything studied, subject pages of key ideas and books, and a reading list.
Works offline and can be added to a phone's Home Screen.

## Files

- `index.html` - the app (it ships with an empty library)
- `sw.js` - offline support. **Bump `VERSION` in this file whenever any file changes**, or phones keep the old copy.
- `manifest.webmanifest`, `icons/` - Home Screen name and icon (`icons/source/icon.svg` is the drawing)
- `fonts/` - Fraunces and Inter (SIL Open Font License), bundled so the app looks right offline

## Your library

The library, reading list and daily scores are stored on each device (`localStorage`, keys `ll-library` and `ll-days`).
They are deliberately **not** in this repo.

- **Add** a summary from a Claude chat by pasting it or picking the file.
- **Add -> Backup -> Export library** saves everything to a file. To restore, pick that file on the Add page and tap Preview. Restoring adds to what is there and never deletes.

Originally built as a Claude artifact.

## Feature ideas

**Suggest a feature** in the app saves ideas on the device and submits them as GitHub issues on this repo
(filled in, then confirmed on GitHub). The code is `ideas.js`, the same file in every app.
