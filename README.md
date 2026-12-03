# sync.

A minimal event board for Lawrence, Kansas, initially focused on DIY music.

## Run
Open `index.html` in a browser, or serve the directory with `python -m http.server 8000` and visit `http://localhost:8000`.

## Deploy
This repository contains the static prototype. In Settings → Pages, select Deploy from a branch, `main`, `/ (root)` and Save. GitHub will display the published URL after deployment.

## Prototype features
- Tonight, next seven days, calendar and category filters
- Event details and illustrated text-based flyer placeholders
- Going and Pondering RSVPs, mutually exclusive and removable
- Local demo profiles and optional display names in attendee lists
- Event submission, visibility options and simulated editor approval

All initial listings and attendee names are fictional. Data is stored in localStorage, not shared across devices. The sign-in and editor queue are simulations, not security controls. Do not use for real private events or personal information. For a public pilot, implement authenticated accounts, shared database, server-enforced access controls, moderation and reporting. Never store hidden locations in publicly delivered client-side data. No tracking scripts or external dependencies.
