# Lori Aznive Berberian — personal website

This repository hosts my GitHub Pages site. It is plain HTML and CSS with no build step:
edit a file, commit, and the site updates in a minute or two.

## Pages
- `index.html` — home
- `research.html` — dissertation chapters and PARCAST
- `publications.html` — publications, in prep, preprints, writing
- `teaching.html` — teaching and mentoring
- `fieldwork.html` — photo gallery
- `cv.pdf` — my CV (the CV menu link opens it). To update, replace this file with a new PDF named `cv.pdf`
- `cv.html` — forwards old links to `cv.pdf`
- `404.html` — shown for broken links

## Folders
- `assets/css/style.css` — all styling. Colors and fonts are at the top under `:root`.
- `assets/js/main.js` — mobile menu and the photo viewer
- `images/` — full-size web photos (about 2000 px wide)
- `images/thumbs/` — small versions used in the gallery and cards (800 px)

## Common edits
**Add a publication:** in `publications.html`, copy one `<li class="pub">…</li>` block and change the text.

**Add a course:** in `teaching.html`, copy one `<li>…</li>` block inside `<ul class="timeline">`.

**Add a photo:**
1. Export it as a JPG (not HEIC). On iPhone: Settings → Camera → Formats → Most Compatible.
2. Resize to about 2000 px wide and put it in `images/` (e.g. `images/18.jpg`).
3. Put an 800 px copy with the same name in `images/thumbs/`.
4. In `fieldwork.html`, copy a `<figure>` block and change the number, caption, and alt text.
5. Use lowercase `.jpg` file names. GitHub Pages treats `.JPG` and `.jpg` as different files.

