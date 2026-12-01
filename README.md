# TVmaze Explorer

A small local web app to search TV series by name, open a series to see its episodes (grouped by season) and cast, and keep a personal watchlist.

| Search | Series detail |
|---|---|
| ![Search results for "breaking bad"](docs/screenshots/1-search.png) | ![Breaking Bad detail page with season tabs and episode list](docs/screenshots/2-detail.png) |
| **Cast** | **Watchlist** |
| ![Cast grid](docs/screenshots/3-cast.png) | ![Watchlist with status filters](docs/screenshots/4-watchlist.png) |

## Purpose

Finding basic facts about a series — when it ran, how many seasons it has, who is in it — usually means clicking through ad-heavy sites. This app answers those questions in three steps:

1. **Search** a series by name.
2. **Open** a result to see its details.
3. **Browse** the episode list per season and the main cast.

**Additional feature: Watchlist.** Any series can be added to a personal watchlist with a status (*Plan to watch*, *Watching*, *Completed*, *Dropped*). The watchlist page can be filtered by status, and the status can be changed or the series removed at any time.

## Data collection

All series data comes from the public [TVmaze API](https://www.tvmaze.com/api) (free, no API key, CC BY-SA).

| App endpoint | TVmaze endpoint | Used for |
|---|---|---|
| `GET /api/search?q=<name>` | `GET /search/shows?q=<name>` | Search results |
| `GET /api/shows/:id` | `GET /shows/:id?embed[]=episodes&embed[]=cast` | Detail page, episodes and cast in **one** call |

- The browser asks only the local Express server for series data. The server calls TVmaze (`src/tvmaze.js`) and returns a cleaned-up version (only the fields the UI needs, HTML stripped from summaries, episodes grouped by season).
- Posters and cast photos are an exception: the browser loads them directly from the image addresses TVmaze supplies, so TVmaze's image server receives your internet address.
- TVmaze allows roughly 20 requests per 10 seconds. Responses are cached in memory for 5 minutes, and a `429` from TVmaze is shown to the user as "try again in a few seconds".

## Data persistence

- **Series data** is not stored; it is fetched live (plus the short in-memory cache).
- **The watchlist** is stored in a local JSON file (`data/watchlist.json` by default, configurable via `WATCHLIST_FILE`). Each entry holds the show id, name, poster URL, TVmaze rating, the user's status and timestamps (`addedAt`, `updatedAt`).
- Writes go to a temporary file first and are then renamed, so a crash cannot leave a half-written file. Writes are queued so two quick clicks cannot overwrite each other.
- The `data/` folder is git-ignored, so personal watchlists never end up in the repo.

## User interaction

| View | URL | What you can do |
|---|---|---|
| Search | `#/` or `#/?q=friends` | Type a series name, see posters, years, network and rating |
| Series detail | `#/show/<id>` | Summary, genres, facts, season tabs with all episodes, cast grid, add to watchlist / change status |
| Watchlist | `#/watchlist` | Filter by status, change status, remove, jump to a series |

Routes live in the URL hash, so searches and series pages can be bookmarked and the browser back button works.

## Setup

Requirements: Node.js 20 or newer. No paid services and no API keys are needed.

```bash
git clone https://github.com/hj7f2ytj8s-sys/TVMaze.git
cd TVMaze
npm install
cp .env.example .env      # optional, defaults work
npm start                 # → http://localhost:3000
```

Run the tests:

```bash
npm test
```

The tests use Node's built-in test runner and fake TVmaze responses (`test/fixtures.js`), so they run offline and never hit the real API. The runner also counts `test/fixtures.js` as a passing entry, so the 28 results are 27 tests plus that file. Latest run: [`docs/test-log.txt`](docs/test-log.txt).

### Project structure

```
server.js            entry point (loads .env, binds to localhost)
src/app.js           Express routes and error handling
src/tvmaze.js        TVmaze client, caching, response normalisation
src/watchlist.js     JSON-file watchlist store
public/              frontend (index.html, app.js, lib.js, styles.css)
test/                unit + integration tests
docs/                test log and screenshots
```

## Learning

- I learned that the browser asks my own local server for series data, and the server then asks TVmaze. Images load directly from TVmaze.
- I learned that one request can return a series together with its episodes and cast, instead of three separate requests. This matters because TVmaze only allows about 20 requests every 10 seconds, and answers are also saved for 5 minutes.
- I learned that the watchlist is saved in a local file that is not uploaded to GitHub. It is first written to a temporary file and then renamed, so a crash cannot leave a half-written file.

### Challenge: The install command failed
- **Problem**: `npm ci`, the command that installs the project's packages, failed because package-lock.json did not match package.json.
- **Approach**: Claude Code found and fixed the mismatch. I did not fix it myself.
- **Takeaway**: The two files must match. If I add or change a package, both have to be updated together.

## Limitations and assistance

**Limitations**
- Search returns at most 10 results (a TVmaze limit) and has no pagination.
- The watchlist is per machine and single-user; there are no accounts and no sync.
- The cache is in memory and is lost on restart.
- Some shows have no poster, rating or cast in TVmaze; the UI shows placeholders.
- Only English UI; summaries are shown in whatever language TVmaze provides.
- If changing or removing an entry fails on the watchlist page, no error message is shown.
- Requests to TVmaze have no timeout, and the cache has no size limit.
- If the watchlist file is damaged, the app shows an empty watchlist instead of an error message.
- Tested on macOS with Node.js 26 only. The setup allows Node.js 20 or newer, but Node.js 20 reached its end of life in April 2026 and was not tested; neither were other operating systems.

**Assistance**
- AI: the code, tests and this README were drafted by Claude (Anthropic). Claude Code then installed the dependencies, ran the tests, clicked through the app in headless Chrome, took the screenshots, found and fixed the lockfile problem described above, and ran the publication audit ([`AUDIT.md`](AUDIT.md)).
- Claude (Opus 5.5, Anthropic) drafted the Learning section from a project summary written by Claude Code; I checked it and confirmed it is accurate.
- External code: [Express](https://expressjs.com/) and [dotenv](https://github.com/motdotla/dotenv).
- Data and images: [TVmaze](https://www.tvmaze.com/) under CC BY-SA.
- License: the code is available under the [MIT License](LICENSE). It does not cover TVmaze's data and images.
