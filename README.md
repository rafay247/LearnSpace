# LearnSpace

LearnSpace is a **single-file, offline-first** learning notes app built with plain HTML/CSS/JS and **IndexedDB**.

## Features

- **Subjects → Topics → Content** hierarchy
- **Rich text content editor** (Quill) with offline fallback to plain text
- **Favorites (★)** with a sidebar on Home and on the Content screen
- **View / Edit / Delete** content
- **Delete subjects/topics** with confirmation
- **Light / Dark mode**
- **Offline support** via a Service Worker (caches the app shell)

## Run

Because this app uses a Service Worker, it works best served from a local web server (not `file://`).

### Option 1: Python

```bash
cd /path/to/learn_space
python3 -m http.server 5173
```

Open `http://localhost:5173`.

### Option 2: Node

```bash
npx serve .
```

## Data storage

- Data is stored locally in your browser using **IndexedDB** (`LearnDB`).
- Clearing site data / browser storage will remove your subjects/topics/content.

## Notes

- The rich editor loads from a CDN. If you are offline on first load, the app will fall back to a plain textarea for content.
- Favorites are stored on each content record (`favorite: true/false`).

