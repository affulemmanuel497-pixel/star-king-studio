# STAR KING STUDIO
Code. Build. Innovate.

## Put it online with GitHub Pages
1. On github.com create a PUBLIC repository named `star-king-studio`.
2. Unzip `star-king-studio.zip`. Tap Add file > Upload files, select ALL the files, then Commit changes.
3. Settings > Pages > Source: Deploy from a branch > main, / (root) > Save.
4. Wait a few minutes, then open https://YOUR-USERNAME.github.io/star-king-studio/
5. Chrome menu (three dots) > Add to Home screen > Install.

Updating later: upload the new files into the same repository.

## Run on a computer
Unzip, open a terminal in the folder, run `python3 -m http.server 8000`, open http://localhost:8000
Do not just double-click index.html: install and offline mode need a web address.

## Files
index.html, app.js, app.css, sw.js, manifest.json, icon.svg, icon-192.png, icon-512.png,
4 font files (.woff2). Upload ALL of them together.

## How to use it
1. Paste Website: enter name, day, company, type, paste your HTML, then Save and Run.
2. Editor / Preview / Files / Console tabs switch screens when the phone is upright.
3. Run shows your changes. While an HTML file is open, Run shows that page.
4. Problems: red = error, yellow = warning. Tap Go to Line.
5. Projects: edit details (day, company, type, Posted), Open, or Run Fullscreen.
6. Record: turn the phone sideways, choose Desktop, Phone or Present, then start Android's screen recorder yourself.
7. TV Mode: then tap Cast on your Pixel 8 yourself.
8. Export: ZIP or single index.html.

Daily routine: paste > run > fix problems > set details > record > mark Posted > export a ZIP backup.

## Test checklist
Tested on 30 Dec 2026 in desktop Chromium, including Pixel 8 screen sizes (simulated, not a real phone).

| Test | Result |
|---|---|
| Change index.html, Run, simulator updates | PASS |
| style.css changes preview | PASS |
| script.js buttons work | PASS |
| console.log/warn/error in Console with time | PASS |
| Broken JavaScript: red error, file, line, Go to Line | PASS |
| Create project, refresh, still saved | PASS |
| Create, rename, duplicate, delete files | PASS |
| Export ZIP and single index.html; import ZIP | PASS |
| Fullscreen, Recording Mode, TV Mode | PASS |
| Pixel 8 size portrait and landscape, desktop | PASS |
| Preview code cannot reach the Studio | PASS |
| Manifest valid, offline reload (local server) | PASS |
| Install on your real Pixel 8 | NOT TESTED |
| Casting to your TV | NOT TESTED |
| Touch typing, copy/paste, screen recording on real phone | NOT TESTED |
| Your live GitHub Pages address | NOT TESTED |
| Firefox and Safari | NOT TESTED |

## Known limitations
- Editor is CodeMirror 6, not Monaco (Monaco does not officially support phone browsers). It is built in, so it also works offline.
- Terminal runs only: help, ls, cat, open, touch, rm, run, clear, date. No Node.js or server.
- Error checks are not complete. "No problems found" does not prove the code is perfect. Some errors have no line number.
- Files your JavaScript loads itself (fetch, new Image, import) are not read from the project.
- localStorage in the preview is temporary and empties on each Run.
- Projects live only in this browser. Clearing Chrome data deletes them. Export ZIP backups.
- Websites that use online fonts, images or APIs need internet.
- Fullscreen may not be supported on iPhone Safari.
- Image uploads are limited to 4 MB each.
