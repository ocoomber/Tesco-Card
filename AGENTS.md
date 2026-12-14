# AGENTS.md

## This repo

A one-person web app: a single static page that shows a photo of a QR code.
No build step, no dependencies, no tests, no CI. `index.html` and `sw.js` are
served straight from the repo by GitHub Pages.

## Push straight to main

Commit and push to `main` without asking for confirmation. Do not create
branches or pull requests for ordinary changes, and do not stop to ask
"shall I push?" — pushing is the expected end of a change.

- Commit messages: short imperative subject, then a body explaining why if the
  change is not self-evident.
- Push immediately after committing; do not leave work uncommitted.
- It is fine to push work that has not been tested on a real phone. The owner
  tests on-device afterwards and accepts the risk; this is a personal app, not
  production software.

## Bumping the service worker

`sw.js` is cache-first for navigations. Any change to `index.html`,
`manifest.json` or the icons must bump the `CACHE` constant in `sw.js`
(e.g. `qr-card-v4` -> `qr-card-v5`), or installed copies keep running the old
shell. That bump is also what makes GitHub Pages' deploy visible to the phone.

## Storage

The QR image lives in IndexedDB with a `localStorage` mirror; see the comments
in `index.html` and the notes in `README.md`. Keep both stores in step, and keep
the `qr_saved_at` / `qr_ever` canaries written whenever an image is saved.
