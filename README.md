# Career Dossier Dashboard

A single-file interactive dashboard built from the content of `AAbha.pdf` — covering the **Consulting career goal** and the **Cybersecurity Risk problem statement** for finance companies.

## What's inside
- `index.html` — the entire dashboard (HTML + CSS + JS, no build step, no dependencies to install)

## How to run it in VS Code

1. **Unzip** this folder anywhere on your computer (e.g. Desktop).
2. **Open VS Code.**
3. Go to `File → Open Folder...` and select the unzipped `dashboard` folder.
4. In the VS Code Explorer (left sidebar), click on `index.html` to open it.
5. **Preview it:**
   - Easiest way: right-click `index.html` in the Explorer → **"Reveal in File Explorer / Finder"** → double-click the file to open it in your browser.
   - Or, install the free **"Live Server"** extension in VS Code (Extensions icon on the left sidebar → search "Live Server" by Ritwick Dey → Install), then right-click `index.html` → **"Open with Live Server"**. This auto-refreshes the page whenever you edit the file.
6. The dashboard opens in your browser with two tabs: **Career Goal** and **Sector Problem**. Click between them to explore.

## Editing the content
Everything is inside `index.html`:
- Text content sits in plain HTML between the `<section id="view-goal">` and `<section id="view-problem">` tags — edit it like a normal document.
- Colors and fonts are defined once at the top inside `:root { ... }` — change a value there and it updates everywhere.
- The risk radar chart values live near the bottom of the file in the `buildRadar()` script, in the `values` array — these are illustrative weightings, not sourced statistics, so adjust freely.

No npm install, no server setup, and no internet connection required except for the two Google Fonts loaded via `<link>` (the page still works offline, just falls back to system fonts).
