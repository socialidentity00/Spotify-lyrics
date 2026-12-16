LYRIC NOTCH — NATIVE DRAG FIX

This patch switches window movement to Tauri's built-in deep drag region.
It is intended for the current Tauri 2.12 project (the checked-in Cargo.lock
uses Tauri 2.12.5, which supports data-tauri-drag-region=\"deep\").

Replace these files in the ROOT of your existing Git repository:
  index.html
  src/main.ts
  src/styles.css

Do not replace or delete the .git folder. Do not change the Rust files.

Then run from your repository root:
  git add index.html src/main.ts src/styles.css
  git commit -m "Use native Tauri drag region for capsule"
  git push

GitHub Actions will build a new Windows installer. Install the NEW artifact.

Expected behavior:
- Drag from the capsule background, album art, lyrics, or equalizer.
- Play/pause/previous/next buttons remain clickable and do not drag.
- Dragging does not need a special modifier key.
