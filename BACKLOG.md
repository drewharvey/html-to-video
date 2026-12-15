# Backlog

Known issues and deferred work for h2v. Add new items at the top with the date noted. When an item is resolved, **don't delete it** — shrink it to a one-line summary (date + commit/PR reference) under the `## Done` section at the bottom.

---

_No open items._

## Done

- **2026-12-15** — Page errors fail the export: a `pageerror` (uncaught exception / unhandled rejection) at load or during capture aborts the job with the file, message and first stack line, and no video is written; `--allow-page-errors` downgrades them to warnings. Prompted by a page that threw at load and still exported a full 4K video with content missing. Commit `025d265`.
- **2026-12-15** — Flickering missing/stale tiles in 4K captures: capture browsers launch with `--force-gpu-mem-available-mb=8192` (11–23 bad frames/s → 0 with 6 parallel exports); `H2V_CHROME_ARGS` adds Chrome flags. Commit `8439f51`.
- **2026-11-09** — Scrubbing in `h2v review`: seek-aware animations (`window.seek`) get a play/pause button + scrub slider + time readout, click-the-preview and Space to toggle (with a centre play/pause flash), frame-stepping keys; review injects `__SCRUB__` and drives `seek()` itself, paused position survives live reload. `injectScrubFlag` / `attachScrubber` in `cli.js`; coverage in `tests/test-unit.js`, `tests/test-review.js` and the browser e2e `tests/test-review-scrub.js`.
- **2026-10-07** — Display names for standalone animations in `h2v review`: `<meta name="h2v-title">` (single-file counterpart of a bundle marker's `title=`), falling back to the document `<title>` and then the humanized filename, so bundle frames and standalone files are no longer named two different ways. `extractTitle` / `humanizeSegment` in `cli.js`; demo animation files given matching `h2v-title` tags.
- **2026-10-06** — Recursive discovery + directory grouping for `h2v review`: the scan now walks subdirectories (skipping dotted dirs, `node_modules`, `output`, `captures`), groups the page under a heading per directory, and adds a sticky left-hand table of contents with scroll-spy. `--no-recursive` restores the flat scan; `export`/`bundle` stay non-recursive. `discoverGroupedInputs` / `groupLabel` in `cli.js`; coverage in `tests/test-review.js` + `tests/test-unit.js`.
- **2026-06-29** — Global theme switcher in `h2v review`: header segmented control that sets `data-theme` on every animation iframe at once (themes common to all animations; intersection of declared `h2v-themes`, ≥2 to show), removing it for each animation's default. Lives in `buildReviewHtml`; verified cross-iframe in a real browser.
- **2026-06-26** — VS Code integration / live-reload for `h2v review`: serves the page by default (built-in `http` server + SSE live-reload + file watch), so it auto-reloads in any browser and in VS Code's Simple Browser (⌘/Ctrl-click the printed URL) with no extension; `--no-serve` is the static fallback, `--out` the portable file. Commits `7919353`, `7923718`, `b5fe291`, `489d1c8`.
