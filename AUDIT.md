# Publication audit

Two rounds with the course audit prompt, run by Claude Code (Claude Sonnet 5.5) from the project root. The audit passes were read-only; fixes were made afterwards. The same assistant helped build the project, so this is not an independent review.

## Round 1

- **Date:** 2026-11-25
- **Commit audited:** `8f690cd`

### What was checked

- Git status, tracked and ignored files, and every file path in the history of all branches.
- Pattern search of all commits for API keys, tokens, passwords and private keys. The pattern was tested against fake samples.
- Tracked text for email addresses and local user paths; commit author metadata; PNG text and EXIF chunks.
- `.gitignore`, `.env.example`, `package.json` against `package-lock.json`, imported packages, lockfile download hosts.
- Read in full: `server.js`, `src/`, the JavaScript and HTML in `public/`, `README.md` (against the required topics), `test/api.test.js` and `test/fixtures.js`. The other test files and `public/styles.css` were covered by the searches only (see the follow-up check).
- That the repository page opens without being logged in (HTTP 200).

No secrets, local paths or tracked `.env`, `data/` or `node_modules/` files were found.

### Findings and decisions

| # | Type | Finding | Location | Decision and fix |
|---|---|---|---|---|
| 1 | Confirmed | Lockfile listed different versions and license than `package.json`, so `npm ci` failed. First noticed during installation, just before this audit. | `package-lock.json` | **Fixed:** regenerated from `package.json`. |
| 2 | Confirmed | Learning section described no challenge or how it was approached. | `README.md` | **Fixed:** added the lockfile challenge. |
| 3 | Confirmed | Audit record was an empty template. | `AUDIT.md` | **Fixed:** this document. |
| 4 | Improvement | `.env.local` and similar files were not ignored. | `.gitignore` | **Fixed:** added `.env.*`, keeping `.env.example`. |
| 5 | Improvement | A watchlist file configured outside `data/` would not be ignored. | `.env.example` | **Fixed:** comment now says to keep it inside `data/`. |
| 6 | Improvement | Placeholder file no longer needed. | `docs/screenshots/.gitkeep` | **Fixed:** removed. |
| 7 | Improvement | The 28 reported tests include a helper file that contains no test. | `test/fixtures.js` | **Documented** in the README; no code change. |
| 8 | Improvement | AI assistance note did not mention the audit or the lockfile fix. | `README.md` | **Fixed.** |
| 9 | Improvement | `package.json` says MIT, but there is no `LICENSE` file. | repository root | **Fixed** after round 3: the author chose the MIT License. |
| 10 | Possible concern | Commit metadata includes the author's name, and some commits use a private relay email address. | Git history | **Accepted:** a relay address hides the real one; history was not rewritten. |
| 11 | Possible concern | The server does not check the `Host` header (DNS rebinding). | `src/app.js` | **Accepted:** listens on localhost only and holds only a watchlist. |
| 12 | Possible concern | Screenshots show posters and cast photos served by TVmaze; rights to individual images may differ from the data license. | `docs/screenshots/` | **Accepted** for coursework, with attribution in the README. |

### Checks after the fixes

`npm ci` on a fresh copy of the files succeeded with 0 reported vulnerabilities, and `npm test` reported 28 passed, 0 failed. The ignore rules were checked for `.env`, `.env.local`, `data/` and `node_modules/`.

## Round 2

- **Date:** 2026-11-25
- **Commit audited:** `961e835`

### What was checked

The same prompt on the updated commit, repeating the Git status, tracked file, secret search, personal data and dependency checks and re-reading the README. Additionally: README section headings and relative links, environment variables used against `.env.example`, and the content of the default branch. The screenshot metadata, commit email and lockfile host checks were not repeated in this round (see the follow-up check).

### Results

- No secrets, local paths or email addresses in tracked text, and no secret patterns in any commit.
- `package-lock.json` and `package.json` match on name, license, dependencies and Node version.
- All seven README topics are present, relative links resolve, and both environment variables are documented.

### Findings and decisions

| # | Type | Finding | Location | Decision and fix |
|---|---|---|---|---|
| 13 | Confirmed | The default branch does not yet contain the app, so the README setup steps only work after the merge. | `main` | **Fixed:** merged with pull request #1 (commit `c547d8b`). |
| 14 | Improvement | Limitations did not mention missing error messages on the watchlist page, request timeouts or a cache size limit. | `README.md`, `public/app.js`, `src/tvmaze.js` | **Documented** in the README; code unchanged. |
| 15 | Possible concern | Setup claims Node.js 20 or newer, but only Node.js 26 on macOS was used. | `README.md`, `package.json` | **Documented** in the README. |

### Follow-up check (2026-11-26)

On commit `3ac2f48`: the screenshots had no text or EXIF metadata, all lockfile downloads pointed to the npm registry, commit email types were as in finding 10, and no source or test file had changed since round 1. The remaining test files and `public/styles.css` were read. No new findings. This was not a third audit round.

## Round 3

- **Date:** 2026-11-30
- **Commit audited:** `c547d8b` (`main`)
- **Run by:** the author submitted the course audit prompt to Claude Code, opened on this project, in the conversation that had also built and fixed it, so this is not an independent review.

### What was checked

Git status, tracked, ignored and remote branches; a secret search of all 10 commits; paths in history; email addresses and local paths; commit email types; lockfile against `package.json` and its download hosts; image metadata; ignore rules; the server, front end (except `styles.css`) and test files read again. No project code was run during the audit.

No secrets, `.env` files, email addresses or local paths were found.

### Findings and decisions

| # | Type | Finding | Location | Decision and fix |
|---|---|---|---|---|
| 16 | Confirmed | "The browser never calls TVmaze directly" was incomplete: images load directly from TVmaze's addresses. | `README.md`, `public/app.js` | **Fixed** in the README. |
| 17 | Confirmed | A series response arriving after the user had left could replace the new page. Found by reading the code, then reproduced. | `public/app.js` | **Fixed** and tested. |
| 18 | Improvement | Editor folders, coverage output and key files were not ignored. | `.gitignore` | **Fixed.** |
| 19 | Improvement | The test log gave no date, commit or Node.js version. | `docs/test-log.txt` | **Fixed:** tests rerun and log rewritten. |
| 20 | Possible concern | A damaged watchlist file would appear as an empty watchlist. | `public/app.js`, `src/watchlist.js` | **Documented** in the README. |
| 21 | Possible concern | Setup allows Node.js 20, which is past its end of life and untested. | `README.md`, `package.json` | **Documented** in the README. |
| 22 | Possible concern | The challenge reads as the author's own experience, while the assistance note says Claude Code found and fixed it. | `README.md` | **Open:** to be rewritten by the author. |

The audit also repeated finding 9 (no license), which is now fixed.

### Checks after the fixes

On commit `c90dc87`, `npm test` passed and a browser walkthrough of the running app passed (see [`docs/test-log.txt`](docs/test-log.txt)).

### Remaining limitations and accepted risks

- Author name and relay email address in Git history (finding 10).
- No `Host` header check (finding 11).
- Rights to individual TVmaze images (finding 12).
- The watchlist page error handling, request timeout and cache limit (finding 14).
- A damaged watchlist file appears as an empty watchlist (finding 20).
- Node.js 20 is allowed but past its end of life and untested (finding 21).
- The challenge text still needs the author's own account (finding 22).

### Not verified

- Behaviour on Node.js 20, Windows or Linux.
- The two other course projects and any shared root README; this audit covers this project only.
- A pattern search and manual review cannot prove that no sensitive data or security problem exists.
