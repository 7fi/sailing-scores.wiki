# API

Sailing Scores' pages get all their data from a JSON REST API under `/api`, served by Nitro (Nuxt's server). Each route is one file in `server/api/`, named after its path and HTTP method: `server/api/regattas/[season]/[slug]/rotation.get.ts` answers `GET /api/regattas/{season}/{slug}/rotation`. In the app, every call goes through the modules in `app/services/`.

## Conventions

- **Path parameters** name the thing being read or changed, using the same slugs as the page URLs: `{season}` is `f26` or `s27`, `{slug}` is a regatta, `{team}`, `{venue}` and `{sailor}` are slugs, and `{id}`, `{entryId}`, `{penaltyId}` and `{userId}` are database ids.
- **Query parameters** filter or choose what to read, such as `?season=f26`, `?q=`, `?lat=&lon=`.
- **Request bodies** are JSON. The server validates them with zod (`shared/validation/schemas.ts`), and the editors check the same rules before sending.
- **Errors** come back with an HTTP status code (400 bad input, 401 not logged in, 403 not allowed, 404 not found, 409 locked or conflicting, 422 breaks a rule). The body is `{ message, data: { errors: [...] } }`, written as sentences the pages show as they are.
- **Logging in** sets a session cookie, and routes that need an account read it. Writes to `/api/me` and `/api/manage` are refused when a browser sends them from another site.
- **Caching:** public reads are cached for 30 seconds, so a live regatta stays fresh without rescoring on every view. Routes that depend on who is logged in (`/api/auth`, `/api/me`, `/api/manage`, `/api/profiles`) are never cached.

The **Access** column below says who can use each route:

| Access | Who |
|---|---|
| Public | Anyone, logged in or not |
| Logged in | Any account |
| Scorer | The regatta's scorers, managers of its host teams, and site admins |
| RP editor | Scorers, plus managers of a team sailing in the regatta (for their own team's boats) |
| Team manager | The team's coaches, captains and managers, and site admins |
| Admin | Site admins |

## `/api/auth`

| Method | Route | Access | Used for |
|---|---|---|---|
| GET, POST | `/api/auth/**` | Public | Better Auth's own routes: register, log in, log out, change password and read the session. The login and register pages call them through `app/services/auth.ts`. |

## `/api/me`: the logged-in user

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/api/me` | Public | Who is logged in, whether they're a site admin, the teams they manage and the sailor they've claimed. Empty when logged out. Drives the header and which links each page shows. |
| GET | `/api/me/home` | Logged in | The home page's "For you" column: your recent regattas, results of people you follow, regattas you score, your saved places. |
| GET | `/api/me/overview` | Logged in | Your profile page's lists of regattas to score and sailor claims to review. |
| GET | `/api/me/profile` | Logged in | Your own details for the profile editor, including your email. |
| PUT | `/api/me/profile` | Logged in | Change your name and class year. |
| POST | `/api/me/claim` | Logged in | Ask to link a sailor record to your account. A manager of the sailor's team approves it. |
| DELETE | `/api/me/claim` | Logged in | Withdraw your pending claim. |
| PUT | `/api/me/following/{slug}` | Logged in | Follow the sailor or account at `/profile/{slug}`. |
| DELETE | `/api/me/following/{slug}` | Logged in | Stop following them. |
| GET | `/api/me/places` | Logged in | Your saved places, newest first. |
| PUT | `/api/me/places/{id}` | Logged in | Save a place from the weather search (the bookmark). `{id}` is its GeoNames id, and the body is the place as Open-Meteo describes it. |
| DELETE | `/api/me/places/{id}` | Logged in | Remove a saved place. |

## `/api/profiles`

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/api/profiles/{slug}` | Public | A sailor's or account's profile: regattas sailed, regattas scored, teams, who they follow and their follower count. The followers themselves are listed only for their owner, and the response says whether you follow them. |

## `/api/regattas`

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/api/regattas/recent` | Public | The home page: this weekend's and next weekend's regattas, and the site's totals. |
| GET | `/api/regattas/{season}/{slug}` | Public | A regatta's details and standings, for its Standings tab. |
| GET | `/api/regattas/{season}/{slug}/full-scores` | Public | Every boat's finish in every race, with codes and penalties, for the Full scores tab. |
| GET | `/api/regattas/{season}/{slug}/sailors` | Public | The record of participation (who sailed which races in each boat), for the Sailors tab. |
| GET | `/api/regattas/{season}/{slug}/rotation` | Public | The sail rotation and every team's first sails, for the Rotation tab. |

## `/api/seasons`

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/api/seasons` | Public | Every season, newest first, with the current one marked. Fills the season pickers. |
| GET | `/api/seasons/{season}` | Public | One season's regattas, for its season page. |

## `/api/teams`

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/api/teams` | Public | Every team with its conference and whether it has sailed recently, for the Teams page. |
| GET | `/api/teams/{team}?season=` | Public | A team's regattas in one season (default: the current one). |
| GET | `/api/teams/{team}/roster?season=` | Public | A team's roster in one season. |

## `/api/sailors`

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/api/sailors/{sailor}` | Public | A sailor and their results. The pages use `/api/profiles/{slug}` instead, which adds follows and accounts. |

## `/api/venues`

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/api/venues` | Public | Every venue with its regatta count and last and next regattas, for the Venues map and table. |
| GET | `/api/venues/{venue}` | Public | One venue's location and regattas. The page then asks Open-Meteo for its weather. |

## `/api/places`: this site's data around a weather place

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/api/places/nearby?lat=&lon=` | Public | Venues within 25 km of a place, with their regattas, host teams and most frequent sailors, for `/details/{id}`. |
| GET | `/api/places/venue-counts?at=lat,lon;lat,lon` | Public | How many venues are within 25 km of each search result, so places near sailing are listed first. |

## `/api/search`

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/api/search?q=` | Public | This site's regattas, teams, sailors and venues matching the search, shown under the weather places on `/search`. |

## `/api/manage`: running regattas and teams

Everything here needs an account. Each route checks the user's role before it reads or changes anything.

### Forms and regattas

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/api/manage/options` | Logged in | Venues, boat classes and teams to choose from in the regatta form. |
| POST | `/api/manage/regattas` | Team manager | Create a regatta. Its creator becomes a scorer. Returns its season and slug. |
| POST | `/api/manage/seasons` | Admin | Add a season. |
| POST | `/api/manage/claims/{id}` | Team manager | Approve or reject a sailor claim (`{ approve }`). |

### One regatta: `/api/manage/regattas/{season}/{slug}`

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `…/access` | Public | Whether to show the regatta's Manage tab to the logged-in user. |
| GET | `…` | RP editor | Everything the manage pages show: details, teams, scorers, races, finishes, penalties, standings and rotation. |
| PUT | `…` | Scorer | Change the regatta's details and hosts. |
| DELETE | `…` | Scorer | Delete the regatta and everything in it. |
| POST | `…/status` | Scorer | Finalize the regatta, which locks it. Only admins can reopen it. |
| POST | `…/entries` | Scorer | Add a team (`{ teamId }`). Adding a team twice enters a second boat set. |
| DELETE | `…/entries/{entryId}` | Scorer | Remove a team with its finishes, penalties and RP. |
| POST | `…/scorers` | Scorer | Add a scorer by their account's email. |
| DELETE | `…/scorers/{userId}` | Scorer | Remove a scorer. |
| PUT | `…/races` | Scorer | Save one race's finishes (every division's in combined scoring) and rescore. |
| DELETE | `…/races?number=&division=` | Scorer | Delete a race and its finishes. |
| PUT | `…/rotation` | Scorer | Replace the sail rotation: style, races per set and each team's first sail. |
| POST | `…/penalties` | Scorer | Add a team penalty. |
| DELETE | `…/penalties/{penaltyId}` | Scorer | Remove a team penalty. |
| GET | `…/rp/{entryId}` | RP editor | One boat's record of participation, with the team's roster to choose sailors from. |
| PUT | `…/rp/{entryId}` | RP editor | Save which sailors skippered and crewed in which races. |

Every write that changes results rescores the regatta in the same transaction. Writes are refused once a regatta is final.

### Teams: `/api/manage/teams/{team}`

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `…/roster?season=` | Team manager | The roster editor for one season, with the team's other sailors to add. |
| POST | `…/roster` | Team manager | Add existing sailors to a season's roster, or create a new sailor. |
| DELETE | `…/roster/{sailorId}?season=` | Team manager | Take a sailor off a season's roster. |
| GET | `…/managers` | Team manager | The team's coaches, captains and managers. |
| POST | `…/managers` | Team manager | Add a manager by email, or change a manager's role. |
| DELETE | `…/managers/{userId}` | Team manager | Remove a manager. |

### Site administration

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/api/manage/users?q=` | Admin | Every account and its roles, filtered by name or email, for `/admin/users`. |
| PUT | `/api/manage/users/{id}/admin` | Admin | Make an account a site admin. |
| DELETE | `/api/manage/users/{id}/admin` | Admin | Remove an account's site admin role (not your own). |
| PUT | `/api/manage/venues/{venue}` | Admin | Correct a venue's location: its map pin and the weather shown for it. |

## Outside `/api`

| Method | Route | Access | Used for |
|---|---|---|---|
| GET | `/burgees/{team}` | Public | A team's burgee as a PNG, or a plain pennant for teams without one. Shown next to team names across the site. |

## External API

The weather data comes from [Open-Meteo](https://open-meteo.com). The pages call it directly through `app/services/weather.ts`, not through this API:
- **Geocoding** for the place search and `/details/{id}`.
- **Forecast** for conditions now and the 7-day forecast.
- **Archive** for wind at past regattas.
- **Marine** for water temperature and waves.
