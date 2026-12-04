<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="refresh" content="0; url=index.html">
  <title>Flora</title>
</head>
<body>
  <p><a href="index.html">Open Flora</a></p>
</body>
</html># Flora — Plant Kingdom Study App

A single-file, **fully offline** web app for learning plant biology.

## Offline guarantee

After the first load, **everything essential works without internet**:

- All 28+ topic units (cell biology → ecology, taxonomy, pathology, cultivation, etc.)
- Practice quizzes with explanations
- Flashcards
- Full *Plant Cell Biology* textbook (22 chapters) embedded in the file
- Chapter review questions + essay marking points
- Personal notes + photos
- Specimen / herbarium log
- Progress tracking and bookmarks
- Export / import of your data

Optional AI features (extra questions, study-guide generation, translation, Ask Flora, Research) only appear when you configure a backend server. Without a server they simply stay disabled — the rest of the app is unaffected.

## How to use

1. Open `flora.html` in any modern browser (Chrome, Firefox, Safari, Edge).
2. Enter a name (stored only on this device).
3. Browse topics from the home grid or the sticky icon bar.
4. Use **Backup data** / **Restore backup** on the home screen to move your progress between devices.

No installation, no account, no internet required after the first open.

## Optional AI server

If you later host a small API that implements:

- `GET /api/health` → `{ "ai": true }`
- `POST /api/ask`
- `GET /api/research?q=...`

…you can enable the advanced features via the **Server settings** button. This is completely optional.

## Files

- `flora.html` — the complete application
- `README.md` — this file

Enjoy studying plants.
