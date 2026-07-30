# Submission Pipeline

A small static site tracking your academic writing submissions. No build step,
no npm, no frameworks, no CDN — plain HTML/CSS/JS that works by double-clicking
`index.html`, even offline.

## Files

- **`projects.json`** — the data. This is the only file you edit by hand.
- **`build.py`** — regenerates `data.js` from `projects.json`. Run it after
  every edit: `python3 build.py`
- **`data.js`** — auto-generated, do not edit directly.
- **`index.html`** — landing page: what's due in the next 30 days and its
  next action, everything else sorted by date, and a month-at-a-glance strip.
- **`project.html`** — detail page template. Every project links here as
  `project.html?id=<project-id>`.
- **`open-questions.html`** — every unresolved question across all projects,
  in one place.
- **`style.css`**, **`script.js`** — shared styling and rendering logic.

## Updating the tracker

1. Open `projects.json` in any text editor.
2. Edit the fields for the project(s) that changed (see the schema notes in
   `CLAUDE.md` for what each field means).
3. Run `python3 build.py` to regenerate `data.js`.
4. Reload `index.html` in your browser (or just ask Claude Code to make the
   edit and regenerate for you).

No other file needs to change for a normal update — `index.html`,
`project.html`, and `open-questions.html` all read live from `data.js` at
load time, so adding/removing/editing a project is a one-file edit plus a
one-command regenerate.

## Why one detail-page file instead of seven

`project.html` is a single template that reads the `id` query parameter
(`project.html?id=mobile-disconnection`) and renders that project's record
from `data.js`. This keeps the data in one place instead of duplicating
markup per project, while every project still gets its own stable link from
`index.html` and `open-questions.html`.
