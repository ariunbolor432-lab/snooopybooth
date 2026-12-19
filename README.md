# Snooopybooth

**A little happiness, one photo at a time.**

Snooopybooth is a free web photobooth that runs in your browser. You take photos with your camera (or upload them) in 1, 2, 3 or 4 photo layouts, then customize the picture with frame colors, stars, photo filters, quotes and captions, and stickers (your own pictures, emoji and word stickers), and download the finished image.

Presented by Ariunbolor (202617195).

## Runtime environment

- Language: Python 3.13 (any Python 3.9+ should work)
- Web framework: Flask 3.x (see `src/requirements.txt`)
- Front end: HTML, CSS and plain JavaScript (no build step)
- Database: **none.** The app does not use PostgreSQL or any database. Saved stickers and website pictures are kept in the browser's `localStorage`.

## How to run

```bash
git clone https://github.com/YOUR_GITHUB_ID/YOUR_REPO.git
cd YOUR_REPO/src
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Then open http://localhost:5000 in your browser. The camera only works on `localhost` or `https`, and the browser will ask you to allow camera access.

## How to run each demo situation

1. **Normal run and result verification:** Choose a layout in step 1, click "Start camera", then "Take photo" (or "Take all (timer)"). Change the frame, filter, caption and stickers, then click "Download picture". Open the downloaded PNG and check that it matches the preview.
2. **Concurrent transactions:** Not applicable, because the app has no database and no server-side state.
3. **Invalid input:**
   - Click "Download picture" with no photos: an alert says to take or upload a photo first.
   - Click "Add" under "Words sticker" with an empty box: an alert asks you to type some words.
   - Click "Bigger", "Rotate left" or "Delete selected" with no sticker selected: an alert asks you to click a sticker first.
   - Click "Start camera" and block the permission: a message explains how to fix it.
4. **Interruption during execution and rollback:** Not applicable, because there are no database transactions. If the page is closed mid-edit, nothing is saved except the stickers in `localStorage`.

## Demo video

TODO: paste your YouTube (Unlisted) or Google Drive link here.

## Repository layout

```
README.md
.gitignore
docs/
  Ariunbolor_user-scenario.md
  Ariunbolor_spec.xlsx          requirements, features, functions, test sheet
  Ariunbolor_report.tex / .pdf  final report (compile with XeLaTeX)
  *.png                         figures used in the report
src/
  app.py                        Flask server
  requirements.txt
  static/index.html             the whole photobooth page
slides/
  Snooopybooth_slides.pdf / .pptx
```

Not included because the project has no database: `sql/`, the ERD and `.env.example`.
