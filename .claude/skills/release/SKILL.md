---
name: release
description: Ship a change to Links — bump VERSION, update the handoff and roadmap, push to main and report the new version. Use at the end of every session that changed the app.
---

# Release

1. **Bump the version.** In `index.html`, change `const VERSION = '1.NN';` to the next number (1.13 → 1.14). Keep the line's exact format; `checkUpdate()` reads it with a regex. Skip this step only if the session changed docs or `insights.json` alone.
2. **Sanity check.** Confirm `firebaseConfig` is the real config and the page has no syntax errors. If you touched handicap math, recompute the current index from `seed.json` plus known rounds and compare with before.
3. **Rewrite `docs/handoff.md`.** Update "Last updated", "Live version", what changed, anything half-done, known issues. Replace stale lines; don't append a log.
4. **Update `docs/roadmap.md`** if the owner decided anything.
5. **Commit and push to `main`** with a message starting `v1.NN: <what changed>`.
6. **Tell the owner** the new version number and that GitHub Pages publishes in about a minute; he can tap Check for update in Settings to load it.
