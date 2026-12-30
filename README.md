# Tally Week

A personal weekly training log that installs on an iPhone Home Screen and runs full screen, like an app.
Log gym, classes, runs, food, rest, meds and caffeine per day, Monday to Sunday, with a year view and patterns.

- **App:** plain HTML, CSS and JavaScript in `index.html`, with `manifest.webmanifest` and `sw.js` so it installs and opens offline.
- **Your log:** never stored in this repository. Each device saves to its own storage first, then syncs one `data.json`
  file in a separate **private** repository (`<your username>/tally-week-data`) through the GitHub API, using a
  fine-grained token that can only read and write that one repository.

## Set up

1. Turn on GitHub Pages for this repository: Settings, Pages, Deploy from a branch, `main`, `/ (root)`.
2. Create a private repository named `tally-week-data`.
3. Create a fine-grained token (Settings, Developer settings, Fine-grained tokens) with access to `tally-week-data` only
   and the permission Contents: Read and write.
4. Open `https://<your username>.github.io/tally-week/` on your phone, Share, Add to Home Screen. Open it from the
   Home Screen and paste the token once. Do the same on any other device.

Quick-log links: `#log-gym`, `#log-class`, `#log-run`, `#log-food` and `#log-today` open today's entry directly.
