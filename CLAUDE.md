# CLAUDE.md

## Start here every session
1. Read `docs/handoff.md` (where things stand right now) and skim `docs/roadmap.md` (what's next, what's been ruled out).
2. Do the work.
3. Before you finish: bump `VERSION`, rewrite `docs/handoff.md`, update `docs/roadmap.md` if anything was decided, push to `main`, and tell the owner the new version number. The `release` skill (`.claude/skills/release/SKILL.md`) has the exact steps.

The owner works only from his phone. Anything you ask him to do himself must be doable in a phone browser or the GitHub app — no terminal, no laptop.

## What this is
**Links** is the owner's personal golf handicap tracker: his full score history (about 250 GHIN rounds plus new ones), a World Handicap System index, scoring record, trends and saved courses. He has no club, so nothing is posted to GHIN officially; this is for his own data and trends. One user for now.

Live at https://bjeisenberg11.github.io/Links/

### Rules the owner chose (don't change without asking)
- New rounds can be added, with courses saved for reuse.
- **Built-in course library** (`library.json`, top Chicagoland and destination courses) is used **only for search** when adding a round. It is not shown in his Courses list.
- **Claude's take** card on Overview comes from `insights.json`. A scheduled task rewrites it every Sunday evening when new rounds have been posted, and the owner can ask for it on demand ("refresh Links insights"). The app tells him it refreshes weekly.
- Other users: maybe someday, not now.

## Files
| File | Purpose |
|---|---|
| `index.html` | The app: all HTML, CSS and JS inline. Tabs: Overview, Rounds, Trends, Courses. |
| `seed.json` | GHIN score history, loaded automatically on first launch. |
| `library.json` | Built-in course/tee library for search (rating, slope, par, region, rank). |
| `insights.json` | The "Claude's take" content: `generated`, `roundCount`, `lastRound`, `headline`, `items[]`. |
| `docs/` | `handoff.md`, `roadmap.md`. |

No build step, framework or package.json. Keep it that way unless asked.

## Code map (`index.html`)
- Handicap math follows WHS: `currentRecord()` takes the last 20 differentials and uses the count table for fewer rounds. `SEASONS` holds state posting windows; `season()` says whether a date was in season.
- `VERSION` sits under the `/* ---------- version ---------- */` banner. `checkUpdate()` reads `const VERSION = '…'` from the published page — **keep that exact line format**.
- Preferences (theme, range, reference tee, show insights, library) are per device in `localStorage` key `links.prefs`.
- Boot is at the bottom: `firebaseConfig`, then Firestore with offline persistence.

## Firebase
- Project `links-8bda3`, **compat** SDK v10.12.2 (`firebase-app-compat.js`, `firebase-firestore-compat.js`) — not the modular API the owner's other apps use.
- Data: two docs, `golf/rounds` and `golf/courses`, each `{ items: [...] }`. `saveRounds()`/`saveCourses()` write the whole array. That's fine for one user on one phone, but anything that edits from two places at once would need field-level writes.
- No Firebase Auth. Rules live in the Firebase console.
- Local testing hits the live data. Point at a copy or stub the db before experimenting.

## Hosting and releases
- GitHub Pages from `main` of `bjeisenberg11/Links`. Publishes about a minute after a push.
- **Bump `VERSION` (`'1.13'` → `'1.14'`) on every app change.** It's shown in the app and drives Check for update.
- Push straight to `main`; no branches or PRs unless the owner asks.
