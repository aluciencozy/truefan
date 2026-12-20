# TrueFan — Spoiler-Aware Media Knowledge Graph

A hackathon starter for exploring a story without learning what happens next.
Choose media, enter how far you have finished, and explore the characters,
factions, locations, objects, and relationships revealed up to that point.

Normal wikis, Google searches, and AI assistants can reveal future information
in a title, biography, relationship label, or answer. This project's solution is
a temporal knowledge graph: every fact has a reveal point, and the backend
returns only facts at or before the user's exact progress.

![TrueFan home screen with an anime search box surrounded by series artwork](docs/screenshots/truefan.png)

*Search for a series and set your episode progress to explore the characters and their connections.*

## What works now

- Vite + React + TypeScript dashboard with Tailwind and React Flow.
- Backend media search, selected media, progress selector, graph, and entity details.
- FastAPI health check and hard-coded, backend-filtered graph responses.
- Neon Auth UI for Google-only sign-in, sign-out, account settings, and a protected API identity check.
- Persistent per-user media progress through authenticated FastAPI endpoints.
- Lazy Neon Postgres connection helper; no database or external credentials needed to boot.
- Dynamic AniList search and reusable Neon franchise caches with bounded discovery and explicit expansion.
  Search and universe maps currently show only anime, including TV, movies, specials, ONA, and OVA;
  related manga and novels are excluded from new discovery and cached map responses.
  See [franchise discovery and API details](docs/IMPLEMENTATION.md#search-and-universe-discovery);
  unlock presentation remains a dependency on `fm/truefan-universe-explorer`.
- Automatic experimental character extraction from Kitsu/TVmaze through configurable HF inference.
- Shared Neon graph caching, bounded background jobs, resumable checkpoints, and per-episode filtering.
- Legacy extraction/Q&A placeholder routes remain available; the new media-scoped generation route calls HF.

The fixture is **Lantern Harbor**, a fictional three-episode story. Episode 1
reveals three nodes, episode 2 reveals a faction, and episode 3 reveals an object.
Moving backwards removes later information immediately, including selected details.
Progress 0 gives an empty graph. No real-series spoilers are included in the fixture.

The development fixture remains available through its API and explicit
`/explore?media=lantern-harbor` route; the search UI presents real stories.
Accounts use real Neon Auth when configured. Automatic experimental graphs
now supplement it; existing production deployments require the updated code
and additive schema to enable the new flow.
Saved progress needs the application table initialized as described below.

## Example experience

1. Search for an anime title on the homepage and choose its universe.
2. Open an available world, set your progress, and explore its revealed characters.

For the deterministic development fixture, open `/explore?media=lantern-harbor`
and follow these checks:

1. Select the last episode you **finished**, initially episode 1.
2. Pan/zoom the graph and select Mira to read an introductory description.
3. Finish episode 2 and advance the selector: new connections become visible.
4. Rewind to episode 1: the new faction and its relationships disappear.
5. With Neon Auth configured, use the account icon to sign in with Google.
   Episode changes save automatically; opening a story restores watched progress.

Signed-in progress persists across reloads and devices.
Spoiler-safe profiles and Q&A will share the same progress boundary.

## Architecture and stack

```text
Vite + React browser app (Vercel)
  ├─ Neon Auth: managed users, credentials, sessions
  └─ Same-origin HTTP / JSON → Vercel API proxy → FastAPI (Railway)
                    ├─ reveal-point filtering
                    ├─ JWT verification for user-owned APIs
                    ├─ Neon Postgres (progress and shared caches)
                    ├─ AniList GraphQL (media metadata)
                    └─ Hugging Face Inference Providers (experimental extraction)
```

The frontend is a separate SPA; there are no Next.js, SSR, or frontend API routes.
React Flow uses `@xyflow/react`. Tailwind uses its Vite plugin. React Router handles
`/auth/:path` and `/account/:path`; official Neon UI components handle credentials. FastAPI uses
Pydantic for contracts, pydantic-settings for configuration, psycopg for Postgres,
and PyJWT with cryptography for signed identity verification.

## Repository structure

```text
/
├── frontend/
│   ├── src/
│   │   ├── components/       # Media controls, graph, details, Neon Auth provider/pages
│   │   ├── lib/              # API client, shared API types, Neon Auth client
│   │   ├── App.tsx           # Dashboard state and requests
│   │   ├── main.tsx
│   │   └── index.css
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── vercel.json          # API proxy and SPA route rewrites
├── backend/
│   ├── app/
│   │   ├── main.py           # Endpoints and CORS
│   │   ├── schemas.py        # Pydantic API models
│   │   ├── config.py         # Server configuration
│   │   ├── auth.py           # Verified Neon identity dependency
│   │   ├── database.py       # Lazy Postgres connection
│   │   ├── schema.sql        # Application schema (see docs/IMPLEMENTATION.md)
│   │   ├── init_db.py        # Explicit table setup command
│   │   └── services/         # Progress, filtering, AniList, episode providers, inference, shared graph jobs
│   ├── tests/               # Auth, ownership, and spoiler-boundary checks
│   ├── .env.example
│   ├── Procfile              # Railway start command
│   └── requirements.txt
├── neon.ts                   # Managed Neon Auth policy
├── package.json              # Optional Neon CLI and frontend convenience scripts
├── README.md
├── AGENTS.md
├── .gitignore
└── .env.example              # Combined environment reference
```

## Local development

Use Node.js 22.12+ (or a current LTS), npm, and Python 3.11+.
Run two terminals from the repository root.

Frontend:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Open **http://localhost:3000**. The port is fixed so it matches backend CORS.

Backend (with `uv`):

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) if needed:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

```bash
cd backend
cp -n .env.example .env
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
uvicorn app.main:app --reload
```

Skip copying `.env` if it is already configured. `uv` uses the existing
`requirements.txt`; no `pyproject.toml` or `uv.lock` is required.

Backend (alternative with standard Python/pip):

```bash
cd backend
cp .env.example .env
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

On Windows activate with `.venv\Scripts\activate`. Open **http://localhost:8000/docs**
for interactive API docs. Blank database/HF/Auth variables are fine for the guest demo.
Backend settings load `backend/.env`; Vite loads `frontend/.env`. Root `.env.example`
is a reference, not an automatically shared runtime configuration file.

Checks:

```bash
# In frontend/
npm run typecheck
npm test
npm run build
npm run preview

# In backend/, with .venv activated
python -m unittest discover -s tests
curl http://localhost:8000/health
curl 'http://localhost:8000/api/media/lantern-harbor/graph?progress=1'
curl 'http://localhost:8000/api/media/lantern-harbor/graph?progress=3'
```

The home route (`/`) is the TrueFan search hero, using Catppuccin Mocha and
self-hosted JetBrains Mono. Homepage suggestions are distinct cached franchises
(for example, “Fate Universe”), grouped by surviving franchise ID and strong
AniList relationship membership. Member titles such as “Fate/Zero” find the same
universe while preserving the matching work as its entry point. Suggestions and Enter open it directly
at `/explore?media=anilist-...`, preserving the selected work as its entry point.
Typing is debounced and searches Neon only. Enter or **Discover this universe**
resolves an uncached title using AniList search and the existing bounded discovery
pipeline, with at most three discoveries per explicit search. Unambiguous results
open automatically; ambiguous results stay in the homepage dropdown. Unresolved
equally relevant candidates at the discovery limit require a more specific query.
Labels shorten stored slash/season names for display; names never establish membership.
Franchise search requires the existing Neon cache; provider/storage errors stay inline.
Empty searches stay on the current page. Opening `/explore` without a selected
story shows the shared search; it does not automatically load the development fixture.
The constellation displays story totals without numbered branch labels.
The explorer’s **Find another story** uses the same search component, suggestions,
discovery, and direct universe navigation as the homepage. The TrueFan header link
returns home to search again. The explorer retains media selection,
progress filtering, and account controls. Home-page image nodes are decorative
AniList covers from the top 16 non-adult trending anime, fetched through the backend's
one-hour provider cache. Only IDs and cover URLs are returned; these nodes do not
represent factual story relationships. Loading, missing covers, and provider/image
failures leave neutral circles without blocking search. Static hero SVGs live in
`frontend/public/home/`; the font license is in `frontend/public/fonts/`.
Log in and Sign up use the existing Neon Auth routes.

The two fixture graph calls should return 3 and 5 entities respectively. In
`/explore?media=lantern-harbor`,
the visible graph comes from FastAPI, not a separate frontend fixture. Change episodes and click a node
to verify the graph and details update. Stop FastAPI and reload to check the error UI.

## Environment variables

| Variable | Location | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Backend | Neon Postgres connection string, with TLS parameters from Console |
| `HF_TOKEN` | Backend | Secret Inference Providers token for graph generation, local probes, and `POST /api/media/{id}/extract` |
| `ANILIST_API_URL` | Backend | Defaults to `https://graphql.anilist.co` |
| `FRONTEND_URL` | Backend | Exact allowed browser origin; defaults to `http://localhost:3000` |
| `VITE_API_URL` | Frontend | Development FastAPI origin; defaults to `http://localhost:8000`. Production uses the Vercel API proxy. |
| `VITE_NEON_AUTH_URL` | Frontend | Public branch-specific Neon Auth endpoint; blank disables account UI |
| `NEON_AUTH_BASE_URL` | Backend | Full branch Auth URL, identical to `VITE_NEON_AUTH_URL`; required for protected APIs |
| `NEON_AUTH_JWKS_URL` | Backend, optional | Trusted Neon-supplied JWKS URL override; normally derived from the base URL |
| `NEON_API_KEY` | CLI only, optional | Secret project-scoped automation credential; otherwise use CLI login |

Never put a secret in a `VITE_*` variable: those values are embedded in browser
assets. Never commit `.env`, local `.neon` context, connection strings, session
cookies, passwords, JWTs, or provider/API keys. Restart Vite after environment
changes; production public variables are applied at build time.

## Neon project and basic authentication

The intended project is `orange-bar-85033580`, branch `production`.
`neon.ts` declares `auth: true`; it is a desired policy, not evidence the remote
project has been linked or deployed. Install the local CLI from the root:

```bash
npm install
npm run neon -- login
npm run neon -- link --project-id orange-bar-85033580 --branch production -y
npm run neon -- deploy
# Pull the database URL into the backend file, preserving other settings:
npm run neon -- env pull --file backend/.env --service postgres
```

This uses a project-local CLI rather than requiring a global installation.
The provided `neon.ts` replaces the need to run `neon config init` again.
Optional `neon skills -y` / `neon mcp -y` configure coding-agent integrations;
they are not needed to run the apps and may modify agent configuration files.

The minimum account/progress configuration is:

```dotenv
# frontend/.env (public values)
VITE_API_URL=http://localhost:8000
VITE_NEON_AUTH_URL=<the full Auth URL from Neon Console → Auth>

# backend/.env (DATABASE_URL contains a secret)
DATABASE_URL=<connection string from Neon Console → Connect>
FRONTEND_URL=http://localhost:3000
NEON_AUTH_BASE_URL=<the same full Auth URL, including /neondb/auth>
```

Use the same Neon branch for Auth and Postgres. Never derive an Auth endpoint
from a database hostname or project ID. The supplied production Auth URL has been
written to local environment files; it is deliberately not a default in source code.
`NEON_AUTH_JWKS_URL` is optional; use only a trusted value supplied by Neon.
Issuer and audience are derived automatically from the Auth URL origin. No
Next.js cookie secret, Data API URL, frontend database credentials, or application
signing secret is needed. `HF_TOKEN` is unrelated to authentication.

Initialize the application table once, with the backend environment activated:

```bash
cd backend
python -m app.init_db
```

For schema setup, use the direct Neon connection string from Console → Connect
(turn off connection pooling); the app can use the pooled string afterwards.
The additive setup preserves existing progress and leaves Neon's auth tables alone.
See the [implemented schema](docs/IMPLEMENTATION.md#5-actual-database-schema) and
[franchise migration instructions](docs/IMPLEMENTATION.md#additive-deployment-migration).

The account pages use `createAuthClient` from `@neondatabase/neon-js/auth`, its
React adapter, and `NeonAuthUIProvider`, `AuthView`, and `AccountView` from
`@neondatabase/auth-ui`. Cross-origin SDK requests include session credentials.
Account details live on `/account/settings`; legacy security/session links redirect
there. The minimal account page omits provider and session management.
This follows the [official managed-auth guidance](https://github.com/neondatabase/agent-skills/blob/main/skills/neon-auth/references/managed-auth.md).
The frontend provider uses the supported
`social={{ providers: ['google'] }}` and `credentials={false}` options:
Google is the only displayed login method; email/password forms and password
settings are hidden. The existing official React SDK and AuthView remain in use.

### Google-only Neon configuration and redirects

- Google is already Active in the Neon dashboard. In the same branch's Auth
  configuration, disable email/password authentication and remove any other
  enabled login providers if Google-only access must be enforced. Hiding forms
  in the frontend does not disable authentication endpoints in Neon.
- In **Neon Console → Auth → Configuration → Domains**, allow the frontend
  origins. Local development uses **http://localhost:3000**; localhost ports are
  pre-approved by default, but ensure this branch's Allow localhost option has
  not been disabled. For Vercel, add the exact **https://your-app.vercel.app**
  origin and any custom domain, including protocol and without a trailing slash.
  Add each preview origin you use; avoid trusting all of `*.vercel.app`.
- The UI's `redirectTo="/"` returns users to the current frontend origin's root
  after Neon completes login. That origin must be trusted by Neon. The SDK
  restores the browser session, then `.token()` supplies a JWT to FastAPI.
- If using your own Google OAuth client, register the exact authorization
  callback shown by Neon: **`{NEON_AUTH_BASE_URL}/callback/google`**, including
  the full `/neondb/auth` path. This is Google's redirect back to Neon, distinct
  from the localhost/Vercel page Neon redirects to afterwards. Store the Google
  Client ID and Client Secret in Neon, never in `VITE_*` variables. Neon's shared
  Google credentials are for development/testing; use your own for production.
- On Vercel, set `VITE_NEON_AUTH_URL` to this branch's Auth URL, then rebuild.
  Production API calls use the same-origin proxy in `frontend/vercel.json`.
  On Railway, set `FRONTEND_URL` to the exact Vercel frontend origin and use the same `NEON_AUTH_BASE_URL`. Backend CORS
  currently accepts one frontend origin; Neon trusting a preview does not
  automatically permit that preview to call FastAPI directly.

See the official [OAuth setup](https://neon.com/docs/auth/guides/setup-oauth),
[trusted domains](https://neon.com/docs/auth/guides/configure-domains), and
[React Auth UI guide](https://github.com/neondatabase-labs/ai-rules/blob/main/references/neon-auth-ui-react-spa.md).

FastAPI credentials are separate: `authClient.token()` issues a bearer JWT.
The installed Neon Auth 0.5.0-beta SDK incorrectly applies its session cache to
`/token`. The API client uses the SDK's `X-Force-Fetch` option to bypass that cache;
the SDK strips the header before sending the request. Remove this workaround
when an SDK upgrade fixes the cache behavior. Run the regression check with
`node --test tests/auth-api.test.mjs` from `frontend/`.
`current_user()` uses the full Auth URL plus `/.well-known/jwks.json` for keys,
checks EdDSA signatures, and requires issuer and audience equal to the Auth URL's
origin. It also checks expiry, issued-at, and a nonempty user subject. The full
`/neondb/auth` path belongs in the JWKS URL, not the issuer/audience. These rules
follow [Neon's Python JWT verification example](https://neon.com/docs/auth/guides/plugins/jwt).
Session cookie identifiers are not accepted as JWTs. Tokens are never logged or
stored by application code. Every saved-progress query includes the verified
subject; the browser cannot choose another user ID.

Missing/invalid bearer credentials return 401. Missing configuration, unavailable
keys, or unavailable progress storage return 503. Public demo graph endpoints
stay accessible to guests. Sign-out ends the SDK browser session, but an issued
JWT can remain valid until expiry; no immediate bearer-token revocation is promised.

### Verify the real flow

1. Run both apps, then open `/auth/sign-in`; only the Google login button should appear, without email/password fields.
2. Click Google, complete sign-in, and confirm you return to the dashboard with an Account session.
3. Open a story and select episode 2. The footer should show **Saved** after the authenticated progress request completes.
4. Rewind to episode 1: later facts disappear while watched history remains at episode 2.
5. Reload and reopen the story: the session and watched episode 2 should restore automatically.
6. Visit `/account/settings` to update account details or sign out; `/account/security` and `/account/sessions` redirect there.
7. Sign out via `/auth/sign-out`. The dashboard should show sign-in links; private API requests without a JWT must return 401.
8. Sign in as another user and verify there is no saved progress until that user updates an episode.

If authentication works but `/token` does not, inspect trusted domains, cross-origin
cookie blocking, and the Auth URL. Safari/third-party cookie policies can prevent
the direct cross-origin session flow; same-parent-domain or proxy deployment may
be necessary. A build or a mocked JWT test is not proof of a live Neon login.

## Frontend/backend communication and contracts

`frontend/src/lib/api.ts` uses relative URLs in production. Vercel forwards
`/api/*` and `/health` to Railway before the SPA fallback, so browsers connect
only to the frontend hostname for app data. This avoids failures on networks
that block the shared Railway hostname. Vercel external rewrites are not cached
by default; authenticated requests keep their bearer tokens. Development calls
FastAPI directly using `VITE_API_URL`; there is no Vite proxy. FastAPI allows
the configured frontend origin and the Content-Type/Authorization headers.
It never connects to Postgres on startup.
Pydantic models appear at `/docs` and `/openapi.json`; frontend interfaces mirror
these contracts in `src/lib/types.ts`.

| Endpoint | Contract / starter behavior |
| --- | --- |
| `GET /health` | `{ "status": "ok", "mode": "demo" }`; does not imply DB/provider readiness |
| `GET /api/media/search?q=...` | See [search behavior](docs/IMPLEMENTATION.md#search-and-universe-discovery) |
| `GET /api/media/trending` | Public; `{ id: number, cover_url: string }[]` for up to 16 non-adult anime in AniList `TRENDING_DESC` order; HTTPS AniList CDN covers only; one-hour provider cache; provider failures return 502; no DB/Auth required |
| `GET /api/universes/search?q=...&discover=false` | Public; `{ results: [{ franchise_id, title, entry_media_id, cover_url }], auto_open }`; five distinct cached franchises; `discover=true` permits bounded on-demand discovery when no cached match exists |
| `GET /api/media/{id}` | One `Media`; unknown IDs return 404 |
| `GET /api/media/{id}/universe` | Public cache-first franchise graph; `root_id` remains the exact selected work |
| `POST /api/media/{id}/universe/expand` | Public bounded frontier expansion; body `{ "expected_revision": N }`; stale revision is 409 |
| `GET /api/me/media-state?media_id=...` | Bearer token; 1–50 unique IDs; returns `{media_id, progress, completed, manual_unlocked}[]` |
| `PUT /api/me/media-state/{id}` | Bearer token; supplied `completed`/`manual_unlocked` flags only; marking completed advances progress to the known final unit; other updates and unknown totals preserve saved units |
| `GET /api/media/{id}/graph?progress=N` | Required non-negative completed unit; returns filtered `GraphResponse`; out-of-range returns 422 |
| `POST /api/media/{id}/extract` | Bearer token plus `GraphExtractRequest` (`summary`, `source`, `reveal_point`, viewer `progress`); calls Hugging Face with server-only `HF_TOKEN`/`HF_MODEL` and returns React Flow `{nodes, edges}` (`FlowGraphResponse`, `origin: "ai"`, unverified). On any provider failure (timeout, 429, bad output, no token) it returns the curated graph from Neon (`origin: "database"`), the in-code seed (`"builtin"`), or an empty graph for uncurated titles. Every path is filtered by `progress`; progress beyond total 422. Separate from the cached, queued `POST /api/media/{id}/generation` |
| `POST /api/extract` | `ExtractRequest`; returns 501 with a typed `not_implemented` message |
| `POST /api/ask` | `AskRequest`; returns 501 without generating an answer |
| `GET /api/me` | Bearer token required; returns `{ "id": "verified-user-subject" }` |
| `PUT /api/me/progress/{media_id}` | Bearer token plus `{ "unit": N }`; upserts only this user’s progress; invalid units return 422 |
| `GET /api/me/progress/{media_id}` | Bearer token; returns `UserProgress` or `null` when unsaved |

Visible character entities also include nullable `portrait_url` (medium) and
`portrait_large_url` (large) from AniList. The backend matches normalized names,
name order, and aliases against the selected media's `anilist_id`, after episode
filtering. Ambiguous matches keep monograms. Cast pages reuse the existing
one-hour AniList cache; names, aliases, biographies, and future cast entries are
never added to the response. Nodes lazy-load portraits; details use the larger
image, with monogram fallbacks on image errors or provider outages. AniList
portraits are general profile art, not episode-specific artwork.

Example graph shape (additional provenance fields omitted here for readability):

```json
{
  "media_id": "lantern-harbor",
  "progress": { "unit": 1 },
  "entities": [
    { "id": "mira", "name": "Mira", "type": "character", "revealed_at": { "unit": 1 } }
  ],
  "relationships": []
}
```

Extraction request:

```json
{
  "media_id": "lantern-harbor",
  "summary": "A manually curated episode summary.",
  "source": "manual:episode-1",
  "reveal_point": { "unit": 1 }
}
```

Q&A request:

```json
{
  "media_id": "lantern-harbor",
  "progress": { "unit": 1 },
  "question": "Who is Mira?"
}
```

## Reveal-point rule and planned database model

All comparisons live in `backend/app/services/graph.py`:

```text
entity.revealed_at.unit <= user.progress.unit
relationship.revealed_at.unit <= user.progress.unit
AND both relationship endpoints are visible
```

Use a canonical integer story-unit ordering per media. Episodes, chapters,
franchise movies, and curated game milestones use the same contract; the media
specifies the unit label. Progress 0 means nothing completed. Seasons/episode
numbers will map into this order through a story-unit table. Branched game
stories will need an explicit path-aware extension instead of guessing a sequence.

The [implemented database schema](docs/IMPLEMENTATION.md#5-actual-database-schema)
is defined in `app/schema.sql`. Generated graphs use episode snapshots in JSONB
so they can be cached across users while retaining progress-specific descriptions.
The following normalized-table layout remains an optional future direction:

| Concept | Planned fields / ownership |
| --- | --- |
| Media | ID, title, media type, unit label, metadata provider IDs |
| StoryUnit / RevealPoint | Media ID, ordered index, season/episode/chapter labels, source references |
| Entity | ID scoped to media, type, introductory name/description, first reveal unit |
| Relationship | ID, media ID, source/target entity IDs, relation type, first reveal unit |
| Source / extracted fact | Source URL or manual document ID, story unit, extraction model/run, review state |
| AppUser / profile | Neon Auth subject ID plus app preferences; no passwords or duplicated sessions |
| UserProgress | Verified user ID, media ID, completed unit, updated timestamp; unique user/media pair |
| neon_auth user/session/account | Managed by Neon Auth; use its actual provisioned schema instead of recreating it |

User-owned progress APIs must derive ownership from verified identity and apply
that owner in every query. Guest progress is transient; signed-in episode changes
save automatically and story entry restores watched progress. Plan foreign keys
for media/endpoints, uniqueness constraints,
and indexes by media/reveal unit. Keep source and review metadata with each fact.

**Important future limit:** a single reveal point on an entity only protects its
introductory description. Later aliases, identities, affiliations, biographies,
and changed relationships must be stored as separately revealable facts or
versions. Do not replace an early description with a full-story biography.

## Universe exploration and release guidance

Search results keep their exact AniList media ID and your typed query. Selecting
an anime opens the growing React Flow universe map described below. **Overview**
fits its visible frontier; **Home world** returns to the main starting entry.
**Enter World** opens the episode-filtered character graph. Returning from
characters keeps the universe canvas mounted. The map uses the homepage's dark
Catppuccin Mocha palette, cover art, and locked/available/completed states.

Explore fits the viewport without a page scrollbar. The graph fills the space
between its header and footer; details scroll inside their own panel. On narrow
screens, the map and details share the remaining height, and minimizing details
gives that space back to the map.

Selecting a character focuses its node and opens a Motion detail panel on the
right half of the desktop canvas (a bottom panel on mobile). Closing restores
the previous camera. Details show only the filtered graph's descriptions,
relationships, and provenance. Character artwork is not supplied by the API,
so characters use monograms. Changing progress immediately removes old graphs
and details. Motion respects reduced-motion settings; layouts do not recalculate
while panning or zooming.

`universeModel.ts` normalizes AniList connections and preserves the original evidence.
PREQUEL reverses progression direction; reciprocal SEQUEL/PREQUEL evidence shares
one connection. A deterministic, cycle-safe progression forest supplies the
prerequisites, unlock arrows, completion previews, and Previous/Next navigation.
Each work has at most one prerequisite. Sequel forks unlock together; they are
not forced into a single release sequence.

The **Main storyline** includes connected TV/TV_SHORT/ONA entries and sequel
movies. **Extras & spinoffs** occupy a separate area below it. OVAs, specials,
and explicitly separate side stories/spinoffs do not become main prerequisites;
sequel descendants of a side-story branch stay in that branch. Alternative,
adaptation, source, and side-story evidence prevents inappropriate branch
merging. Selecting a spinoff follows explicit parent evidence back to the main
story; an optional entry can use its directly connected main-story branch.
These are metadata heuristics, not canonical continuity or spoiler-safe watch
order guarantees.

Prerequisites prefer sequel evidence inside the same storyline, then explicit
parent/side-story/spinoff attachment, then other eligible sequel connections.
Multiple candidate parents prefer the latest dated release preceding the child,
with stable IDs resolving ties; cycles are rejected. Unconnected entries no
longer fall back to the first main release. Other AniList associations never
create automatic unlocks. Missing dates remain unknown.

A fresh viewer starts with the earliest released main entry having no
prerequisite, plus its immediate locked children. Completing an entry makes its
children available and reveals their immediate children as locked previews.
Deeper descendants are absent from the rendered canvas, edge lists, and keyboard
navigation. Completing one entry never automatically completes or unlocks its
entire subtree. Existing completion, positive watched progress, and manual
unlocks preserve access. Their ancestors remain visible as context, but locked
ancestors do not reveal their other children. Unknown episode totals require
explicit completion; rewinding the character spoiler lens does not erase
confirmed viewing history.

Searches for a later locked entry start at the beginning of the main path and
offer **Start here instead** for the searched work. This uses the existing manual
unlock flag without completing ancestors. **Home world** returns to the main
starting entry. Signed-in viewers' state is loaded before the map appears;
account changes reset visibility and focus.

The details panel explains **Available after completing…** and offers a collapsed
**Unlocks after finishing** section with counts for main entries and extras. The corresponding
unlock paths are highlighted. Locked entries use **Undiscovered** instead of
titles throughout the map, panel, tooltips, and accessibility labels; covers
remain blurred. This is a presentation preference: the public universe metadata
API still contains discovered titles and cover URLs. Character facts continue
to be filtered by episode progress in the backend.

Only prerequisite connecting lines appear by default. **Show related connections** adds
relationships between already visible entries, combining multiple types between
the same pair and omitting duplicate prerequisite connections. These dashed
connections do not affect unlocks. Arrow keys follow spatially aligned visible
prerequisites; Previous/Next follow their direction. Click a world or connection
to focus it. **Overview** fits only the visible map and reports its visible count.

`universeLayout.ts` lazily loads ELK and lays out the visible progression forest.
The main storyline sits above extras, separated by at least 180 graph pixels
between padded group bounds. Stable ID-based staggering preserves a constellation
appearance. Spacing accounts for enlarged focused artwork. Growth rebalances the
visible layout around the selected world's existing position, animating the
other worlds without shifting that selection on screen. Hover, watched-unit
changes without new visibility, and relationship overlays do not rerun layout.
Failed layouts use a deterministic spaced fallback; stale layout results are
ignored. Reduced motion applies final positions immediately.

Lines without arrowheads connect directly to node handles and bend subtly toward
the cursor using the original PointerEdge effect. Connection
colors are stable per edge, mixing soft accents with roughly one third pale lavender. Secondary relationships use dashed lines; multiple relationship labels share a
single line. Node movement
and edge shapes animate during rebalancing. **Enter World** retains the cinematic
transition into the existing episode-filtered character graph. The panel uses
relationship metadata rather than provider plot synopses.

Completion does not fetch more provider metadata or run inference. The map grows
within the bounded franchise snapshot already loaded. Backend APIs, discovery
limits, authentication, and saved viewing-state schemas are unchanged.

Guest confirmations/overrides last for the current app session. Signed-in users
load all discovered works' state through deterministic bulk batches of at most
50 IDs and save flags immediately. Merged cached universes may contain more than
50 nodes; they all remain visible.
The compact episode stepper also accepts a typed episode number, with prologue
numbering preserved. Every signed-in change automatically persists watched units;
writes run in order and failures offer a retry. Character loading and generation
status appear in the center of the canvas. The account icon opens an animated
settings/logout dropdown. The frontend saves at least the previously recorded unit
and does not erase completion when you rewind. API completion flags are
authoritative; the frontend never infers completion from an unknown one-unit
fallback or generation coverage. Account changes clear user state. Entry locks
are navigation guidance, not new server authorization; public character API
access and backend reveal filtering remain unchanged.

`Media` adds nullable fuzzy `release_date: {year, month, day}` and
`total_units_known` (false by default; old snapshots remain compatible).
`Universe` retains `root_id`, `media`, raw `relationships` and `truncated`, and
adds nullable `franchise_id` and `cache` (`refreshed_at`, `stale`, `incomplete`,
`revision`, `can_expand`, `limitations`). A cached franchise can be reused through
different entry works while preserving the selected root. The universe expansion API
uses the cached revision and respects configured discovery bounds. Saved frontier
expansion is not guaranteed complete discovery or
a full stale-metadata refresh. Names alone never establish membership.

Deploy the companion backend/cache migration before this frontend: apply its
additive schema with `python -m app.init_db` using the target direct database URL.
`FRANCHISE_CACHE_TTL_SECONDS` is backend-only (default 86400). Missing persistent
storage retains bounded live discovery with null cache evidence. Provider
metadata, membership and dates can be incomplete. Keep collection bounded and
on demand; AniList public API access is not a license to mirror its catalog.
Character extraction, Auth/JWT verification and episode reveal rules are unchanged.

Run `npm test` in `frontend/` (Node 24 recommended) for pure normalization,
release/progression/override, visible-frontier growth, deterministic ELK,
focused-world anchoring, cursor bending, safe locked panels, failed saves,
account switching, and Auth API checks. Backend tests remain in `backend/tests`.

## AniList integration

See [search and reusable franchise discovery](docs/IMPLEMENTATION.md#search-and-universe-discovery)
for the implemented metadata flow and its limitations.
AniList is metadata, not a trustworthy episode-by-episode reveal dataset. Character
biographies and cast lists can themselves contain spoilers, so never send them
straight to a progress-filtered profile. Other media providers can be added later.

## Episode-summary source investigation

The standalone Kitsu/TVmaze comparison reuses the original Jikan probe's HTTP
client, AniList resolver, sampling, and metrics. Run it from `backend/`:

```bash
.venv/bin/python scripts/episode_provider_feasibility.py --output /tmp/truefan-episode-provider-results.json
```

It samples five numbered episodes from each of five anime per provider, verifies
Kitsu external-ID mappings, and uses TVDB IDs to match TVmaze where available.
It separates missing text from request errors and records numbering and specials.
Raw responses stay outside the repository; never commit the results file.
See [the comparison report](docs/episode-provider-feasibility.md) for measured
coverage, matching limits, and why episode safety still needs review. Kitsu is the
stronger candidate in this sample; TVmaze can supplement sparse information.
These provider probes are experiments, not production integrations, and make no
AI calls or Neon writes. The [earlier Jikan report](docs/jikan-feasibility.md) remains a historical
record of that investigation.

## Hugging Face extraction experiment

For a simple one-request check using a made-up story, set `HF_TOKEN` and
`HF_MODEL` in `backend/.env`, install `backend/requirements.txt`, and run from
`backend/`:

```bash
.venv/bin/python scripts/hf_extraction_smoke.py
```

This optional smoke test checks JSON structure, entity names, relationship
endpoints, and exact evidence quotes. It prints the model response and exits
with a nonzero status on failure. It makes no database writes, does not verify
semantic correctness or spoiler safety, and can consume inference credits.
Keep captured model responses outside the repository.

From `backend/`, using the server-only `HF_TOKEN` in `backend/.env`:

```bash
.venv/bin/python -m scripts.hf_extraction_feasibility --output /tmp/truefan-hf-extraction.json
.venv/bin/python -m unittest discover -s tests
```

This bounded experiment resolves UBW and samples the prologue plus episodes 1–5.
Kitsu is primary; TVmaze supplies a matched prologue when Kitsu's episode text is
null. Six independent requests per run use Qwen3-4B-Instruct-2507 through Hugging Face's
nscale provider, with structured JSON and Pydantic validation. Pass
`--model Qwen/Qwen2.5-72B-Instruct:deepinfra` to reproduce the larger-model
comparison; that model uses a custom Qwen license rather than Apache 2.0. Running the script
can consume inference credits. Raw descriptions/responses stay outside the repo.
Lexical grounding rejects missing names, fabricated evidence, and invalid edges;
semantic support and spoiler timing require separate review. Candidates are never
loaded by the production API. See [the extraction report](docs/hf-extraction-feasibility.md)
and [reviewed candidates](docs/data/ubw-extraction-candidates.json).

## Automated graph generation

For the researched replacements of existing caches, see
[source-curated graphs](docs/source-curated-graphs.md). These retain source provenance
and experimental/unverified status, and automatic generation cannot overwrite them.
From `backend/`, `python -m scripts.replace_generated_graphs` dry-runs the exact scope;
`--apply --backup /private/path/graphs-before.json` applies it atomically with a private
backup outside the repository. It preserves user progress and generation history.
Cached reads consume no inference quota, so existing generation limits can stay as-is.

```text
AniList
    ↓
media metadata + characters
    ↓
Kitsu episode descriptions / TVmaze fallback / curated summaries
    ↓
Hugging Face open-source model / Inference Providers
    ↓
structured entities + relationship assertions + source support + provenance
    ↓
automatic schema/source checks + approximate support boundaries
    ↓
Neon Postgres
    ↓
spoiler-aware graph API
```

`services/huggingface.py` now provides the runtime inference adapter. Runtime graphs
are automatically served as experimental/unverified; they are not manually moderated
or imported from offline candidate JSON. Support boundaries are approximate and not
advertised as guaranteed spoiler-safe. See the implementation guide below.

See [the automated pipeline guide](docs/automated-graph-generation.md) for API
contracts, job recovery, provider matching, UBW prologue numbering, quotas, storage,
and limitations. Before deploying the updated backend, run `python -m app.init_db`
with a direct Neon URL. Existing tables/progress remain intact. Configure server-side
`HF_MODEL`, `HF_TOKEN`, and `GENERATION_EPISODE_CAP`; defaults and other controls
are documented in `backend/.env.example`. Changing progress never reruns inference.

The frontend opens a universe from search, focuses media on selection, then opens an accessible work through **Enter anime** or double-click.
New graphs require Google authentication; cached graphs are shared. Save/Retrieve
progress still uses the existing user-owned endpoints. Initial generation is capped
and reports partial coverage honestly. No Vercel/Railway hosting settings were changed.

## Deployment targets

- **Vercel:** root directory `frontend`, Vite preset, `npm run build`, output `dist`.
  Set `VITE_NEON_AUTH_URL` to the same Neon branch used by the backend.
  API calls are proxied to the Railway origin in `frontend/vercel.json`; update
  both API rewrite destinations if the backend hostname changes.
  `VITE_API_URL` is used only during local development. Rebuild after changing
  public variables.
- **Railway:** root directory `backend`, install `requirements.txt`, start
  `uvicorn app.main:app --host 0.0.0.0 --port $PORT` (also in Procfile).
  Set `FRONTEND_URL` to the Vercel origin and configure server-only variables.
- **Neon:** Postgres plus managed Auth on the linked branch. Copy its TLS connection
  URL to Railway `DATABASE_URL`; add the Vercel domain to Neon Auth trusted origins.

No deployment has been performed by this scaffold. No Docker, CI/CD, or auth
middleware framework is required. `frontend/vercel.json` forwards API and health
requests to Railway and rewrites frontend routes to `index.html`, so direct auth
and account links work on Vercel.

## Hackathon scope and next steps

The architecture stays generic, while one polished, verified real series is enough
for the MVP. Aim for media selection, progress selection, a useful interactive
graph, correct backend filtering, basic accounts, and a deployed demo. Keep AI
extraction as a small proof of concept; do not let scraping consume the hackathon.

Recommended next five implementation tasks:

1. Install dependencies, link/deploy Neon Auth, and verify Google sign-in/session/JWT flow end to end.
2. Choose one real demo series; curate story units and review entity/relationship reveal points.
3. Expand the graph schema as more curated stories become available.
4. Coordinate the universe unlock UI with `fm/truefan-universe-explorer`; see the
   [backend contract and frontend dependency](docs/IMPLEMENTATION.md#7-http-api-reference).
5. Run one provenance-preserving Hugging Face extraction experiment, then deploy the demo to Vercel/Railway.

Future features include spoiler-safe versioned profiles, refusal-aware Q&A using
only allowed facts, multi-series support, chapter/movie/game progress, saved
libraries, better graph layout, and reveal animations.

## Known challenges

Reliable relationship and exact reveal-point data is the hardest part. Summaries
can omit facts or blend episodes; wikis often describe an entire story; AI can
hallucinate relationships. Entity resolution, aliases, retcons, alternate paths,
adaptation differences, and cross-franchise order also need explicit modeling.
Source permissions, metadata limits, inference latency/cost, and manual review
will constrain ingestion. Search snippets and even hidden future node counts
can spoil; return only the allowed facts, not the full graph for frontend filtering.

The Neon SDK/UI are prerelease dependencies. Run `npm install` to update the lockfile
after dependency changes and check the installed APIs before upgrading. Neon authentication
needs branch-specific configuration and trusted domains to work in the browser.

## Reference documentation

- [Vite environment variables](https://vite.dev/guide/env-and-mode)
- [Tailwind with Vite](https://tailwindcss.com/docs/installation/using-vite)
- [React Flow quick start](https://reactflow.dev/learn)
- [Neon Auth SDK](https://github.com/neondatabase/neon-js/tree/main/packages/auth)
- [Neon CLI workflow](https://neon.com/blog/just-landed-in-the-neon-cli)
- [Hugging Face Inference Client](https://huggingface.co/docs/huggingface_hub/main/package_reference/inference_client)

## Auth review validation status

The Google-only UI builds and typechecks with the installed official Neon packages.
All nine backend verifier, progress ownership, and graph tests pass using local
Ed25519 fixtures and mocked database queries. Browser inspection confirms the
sign-in page displays only Google, and clicking it reaches Google's live sign-in
page through Neon. The configured live JWKS endpoint returns HTTP 200 with an
Ed25519 public key; FastAPI returns 401 for missing and invalid bearer tokens.
The user's browser completed Google sign-in and received a live Neon session
and JWT. The installed SDK's session cache prevented the API client from
requesting a token; the workaround passes a local regression check using the
installed SDK and HTTP fixtures. Protected API success and Postgres save/retrieve
still require a live check after the fix.
A build, an OAuth redirect, or mocked JWT tests do not prove the complete live flow.

## Community (Figma: Truefan)

`/community` implements the Figma design in typed React components. Shared colors,
local Pixelify Sans/Inter fonts, starry backgrounds, and control styles live in
`frontend/src/index.css`, `frontend/src/components/CommunityPage.css`, and the shared
`AppNavbar` / `GlitterStars` components; original Figma SVG assets live in
`frontend/public/community`. The shared palette
is used throughout the app; Community and Library typography/form tokens are
scoped to their pages to preserve the homepage and constellation explorer styles. The palette
matches the **TRUE FAN Community 1** frame (`123:30`): charcoal `#1e1e2e`, panels
`#181825`, borders `#45475a`, pale text `#cdd6f4`, and lavender `#cba6f7`.
A shared navbar across the homepage, explorer, saved universes, community, and account
pages centers Explore, Saved Universes (`/library`), and Community, with account controls
on the right. Its transparent header and blurred controls blend with each page. The active
link animates gently, respects reduced motion, and moves to a centered second row on
smaller screens. Community and Saved universes retain their gently twinkling dots and
larger star accents; stars remain static when reduced motion is requested.

Every full app load plays a 2.45-second Motion logo intro: the star falls and spins
720 degrees, three dots sweep in from the lower right and trace the arcs with a
white pulse, then their momentum sends the logo right and down before looping into
the navbar. The logo banks with the curve so the large star leads the arcs, then
lands at its original angle. Pages load underneath; interaction resumes after landing,
with a three-second fallback. For the hackathon demo this intro always plays,
including with reduced motion enabled, and refresh replays it. It does not replay
on in-app navigation. The static navbar logo and favicon share the SVG artwork.

In-app page navigation and links opening another Explore story share an orbital
transition: the page pulls back, a light orbits a central star, and the destination
settles in. The destination mounts after a 140 ms departure so its existing requests
run during the journey. `PageTransition` in the frontend route shell uses
`usePageReady` for initial Explore, Library, and Community loading. Normal journeys
take 650 ms; slow data extends the journey to at most 1.2 seconds, then the page's
existing loading/error state appears. Graph generation and background refreshes do
not hold navigation. Dialog/search query edits and story progress controls do not
trigger the effect; spoiler-clearing behavior is unchanged. Reduced motion skips
the effect and hold. Arrival focuses main content, resets forward-navigation scroll,
and restores saved positions for browser Back/Forward.

The full-width Community feed uses smaller typography, media and tag dropdowns
(Any tag shows all categories), search, and latest/popular sorting. Create post opens a
form dialog; conversations open a readable dialog with scrolling posts/replies and a
fixed reply form, native keyboard focus trapping, Escape dismissal, and focus return.
Community supports
post links, optional review ratings, likes, and comments. There are no episode controls
on this page. Saved universes has its own owner-scoped library API, documented below.

Community data is stored in Neon Postgres. With backend dependencies and
`DATABASE_URL` configured, initialize its additive tables once:

```sh
cd backend
python -m app.init_community
```

Initialization creates tables only; community shows user-published posts.
If storage is unavailable, the UI shows a retry control and disables publishing/reactions.
Deploy the updated backend and frontend to make these changes available online;
initialize the tables on the same Neon branch used by that deployment.

Community API contracts (also available in `/openapi.json`):

| Endpoint | Access / behavior |
| --- | --- |
| `GET /api/community/posts` | Public; optional `category` (omitted = all categories), `media`, `q`, `sort`, `include_spoilers`, `offset`; 20 posts per page and `has_more`. |
| `POST /api/community/posts` | Verified Neon bearer JWT; category, media, title, body, `contains_spoilers`, optional rating 1–5 for reviews. |
| `GET /api/community/posts/{id}` | Public; respects `include_spoilers`, including copied post links. |
| `PUT /api/community/posts/{id}/like` | Verified JWT; `{ "liked": true }` or false; one like per user/post. |
| `GET /api/community/posts/{id}/comments` | Public; filters parent and comment spoiler flags; first 100 visible comments, ancestors before replies and chronological within each depth. |
| `POST /api/community/posts/{id}/comments` | Verified JWT; body, `contains_spoilers`, optional `parent_id`; reply targets must be visible in the same post. |
| `POST /api/community/presence` | Public heartbeat with browser `visitor_id` UUID and category `page`; optional verified JWT. |
| `GET /api/community/library` | Verified JWT; only the caller's saved media. |

The visitor badge counts activity within the last 90 seconds, refreshing every
25 seconds while the page is visible. Anonymous visitors are counted by browser,
and authenticated visitors are deduplicated by verified user ID across browsers.
It is an estimate of recent presence, not a fabricated fixed “128” or an exact count
of humans. Counts span Community categories. Public posts use stable pseudonyms;
ownership comes exclusively from the verified JWT, never request-supplied user IDs.

Spoiler posts and comments are excluded in backend queries by default, including
search/media options and comment counts. Authors supply spoiler flags; this does
not automatically detect spoilers or apply graph reveal points to community text.

Validation: frontend build/typecheck, existing SDK token regression, and community
API tests. Real Postgres regression tests use isolated temporary tables and verify
like deduplication, presence expiry/deduplication, filtering, and comments. Run them
with `TRUEFAN_COMMUNITY_DB_TESTS=1 python -m unittest discover -s tests -p test_community.py`.
These tests do not certify a live Google sign-in and publishing session.


### Saved universes

`/library` recreates the Figma **Saved universes** frame (`22:1755`) with original
constellation SVGs repeating in a three-row sequence, anime cover art, and a
planet empty state based on the **Truefan / Website Community — Desktop** frame.
Sign in, select a story in Explore, then click **Save universe**. Library links
open the exact saved work with `/explore?universe=anilist-ID` rather than searching
by title. Existing viewing-progress records also appear, grouped by cached strong
franchise membership. Pins, private 1–5 ratings, and abandoned entries survive
reloads. Search, status/media filters, sorting, and list/grid layouts are functional.
The page stays within the viewport; only the universe list scrolls, with faded
edges blending into the background and no enclosing card. Ratings use gold badges
and actions use SVG icons; the sort control stays compact.

Run `python -m app.init_db` against the deployment database before using the new
API. The additive `user_saved_universes` table stores a catalog root snapshot,
save/exploration timestamps, pin/rating preferences, and an abandonment tombstone,
keyed by verified Neon JWT subject and root media ID. Abandon removes the library
entry, preserves individual viewing history, and suppresses automatic re-import
from progress. Explicitly saving a member of that strong franchise restores the
entry. Weak side-story boundaries do not merge two independently saved universes.

| Endpoint | Access / behavior |
| --- | --- |
| `GET /api/me/universes` | Verified Neon JWT; caller's grouped `SavedUniverse[]`; cached metadata only, no discovery or inference. |
| `POST /api/me/universes/{media_id}` | Verified JWT; explicitly save or restore a universe; bounded cache-first discovery can run on this action. |
| `PUT /api/me/universes/{media_id}` | Verified JWT; `{ "pinned": true }` and/or `{ "rating": 1..5 }`; `rating: null` clears the private rating. Returns updated `SavedUniverse`; unsaved/other-owner entry is 404. |
| `POST /api/me/universes/{media_id}/abandon` | Verified JWT; tombstone caller's saved universe; returns `{ "media_id": "...", "abandoned": true }`. |

`SavedUniverse` includes `media_id`, `title`, `cover_url`, `type`, `format`, ordered
`titles`, `viewed_count`, `total_count`, `coverage_incomplete`, `pinned`, `rating`,
`saved_at`, and `last_explored_at`. Each title includes catalog metadata,
`release_date`, a completion boolean, and `estimated_minutes_watched`. The stats
show **estimated hours watched** across distinct titles in the caller's saved
universes: 22 minutes per episode (including partial saved progress) and 120
minutes per completed movie, including AniList entries with `format: MOVIE`.
If cached universes disagree on a shared title's estimate, the largest estimate
is used so changing pin or sort order cannot change the total.
Known episode totals cap progress and supply the count for completed works;
unknown totals use saved episode progress. Prologues count as one episode unit.
Manga chapters, game milestones, and manual unlocks add no watch time. Removing a
universe removes its exclusive titles from this stat without deleting progress.
A viewed node is a **completed work**
(season, sequel, movie, etc.), not an episode count. Explicit completion flags win;
legacy progress counts as complete only when the work's total is known. Manual
unlocks never count as completion. Known release dates come first, then undated
works, with stable IDs resolving ties. Release order is not guaranteed narrative
chronology. Cached franchise discovery is provisional and bounded, so counts can
grow after discovery/expansion and are labelled as discovered titles. The library
never returns descriptions or character facts. Storage failures are errors with
retry, not fake empty libraries. Account changes clear and abort pending state.

Validation: frontend `npm test`, `npm run build`; backend
`python -m unittest discover -s tests`. Library tests cover work completion,
release ordering, grouped legacy progress, tombstones, verified ownership,
preference validation, repeating previews, pin/rating actions, cancellation,
failed deletion, last-item empty state, and account changes.

## Profile, ranks and badges

The account menu's profile header (avatar, name, current title) links to `/profile`: identity card with the
default avatar (`frontend/public/profile/default-avatar.svg`, the same for everyone), points and rank progress,
four stats shared with Saved Universes (`libraryStats` in `lib/library.ts`), one favorite universe (also settable
from a universe's ⋮ menu), and a badge shelf. The name comes from the Neon session, never this API. The profile is
private and keyed by the verified JWT `sub`. Points are computed on read from existing data; only earned badges
and the favorite are stored. All rules live in `backend/app/services/profile.py`.

| Rule | Points |
| --- | --- |
| Each distinct completed world (deduped by `media_id` across universes) | 10 |
| Each saved, non-abandoned universe with every world completed | +25 |
| Each saved, non-abandoned universe | 5 |
| Each community post you wrote (max 10 posts) | 5 |

| Rank | Points | Badge |
| --- | --- | --- |
| Stargazer | 0 | none |
| Voyager | 50 | `/badges/voyager.svg` |
| Comet | 150 | `/badges/comet.svg` |
| Solaris | 300 | `/badges/solaris.svg` |

The profile's rank card is a segmented track from 0 to the top threshold with a badge node at each milestone
(earned = full colour, not earned = gray with a lock, the next goal pulses); its maths is `badgeTrack` in
`frontend/src/lib/profile.ts`. A user can skip tiers: one profile read inserts every qualifying badge with a shared
`earned_at`, and the rank-up celebration names the highest new one. Add a tier by appending to `RANKS` (and its art
to `frontend/public/badges/`). Earned badges are inserted once (`ON CONFLICT DO NOTHING`) the first time a
profile read sees the user qualify, keep their `earned_at`, and are never revoked. A browser-local flag controls
the one-time rank-up celebration.

Run `python -m app.init_db` to create the additive `user_badges` and `user_profiles` tables.

| Endpoint | Access / behavior |
| --- | --- |
| `GET /api/me/profile` | Verified JWT; `{ points, rank, next_rank, points_to_next, breakdown, stats, favorite, badges, ranks }`. `breakdown` is points per rule. `favorite` is a `SavedUniverse` or `null` (also `null` once abandoned). 401 without a token, 503 if the database or tables are unavailable. |
| `PUT /api/me/profile` | Verified JWT; strict body `{ "favorite_media_id": "<id>" \| null }`. The id must be one of the caller's saved, non-abandoned universes, else 422. Returns the same shape as GET. |

Tests: `backend/tests/test_profile.py` (set `TRUEFAN_PROFILE_DB_TESTS=1` for the opt-in schema test) and
`frontend/tests/profile.test.mjs`.

## Surprise me

"Not sure where to start? Surprise me ✦" (home page and the Explore empty state) opens a pick card: a short
decorative shuffle, then a random pre-cached story with its cover, format · year · episodes, a one-line
episode-1 hook, genre tags and how many characters appear in episode 1. **Start at episode 1** opens
`/explore?media=<id>&progress=1&view=characters&from=surprise`; **Show me its universe** opens `/explore?media=<id>`;
**Pick another** asks again with `exclude=<current id>`.

`GET /api/media/surprise?exclude=<media_id>` is public and never calls AniList or Hugging Face. Eligible titles
are the entries in `backend/app/data/surprise_picks.json` whose curated graph row exists in `generated_graphs`
and has at least 2 entities at progress 1 (checked with `filter_graph`). The list is cached in memory for 5 minutes.
The pick is uniform at random and skips `exclude` when more than one title qualifies. If the database is
unavailable or nothing qualifies, it returns the Lantern Harbor demo. It never returns 500 or an empty graph.
`media.description` is always blank, because AniList synopses can spoil.

| Endpoint | Access / behavior |
| --- | --- |
| `GET /api/media/surprise?exclude=<media_id>` | Public. `{ media, start_progress: 1, hook, tags, characters_at_start, pool_size }`. Cache-only, spoiler-safe at episode 1. |

Explore also accepts `view=characters` (skip the universe map) and `progress=N` (integer, clamped to `0..total_units`,
invalid values ignored). Both apply once on load. `progress` overrides the guest default and saved progress for
that visit only and is never saved automatically. `from=surprise` shows a dismissible explainer (remembered in
`localStorage`).

**Add or remove eligible titles:** edit `surprise_picks.json` (`media_id` matching `^anilist-\d+$`, a hook of at most
120 characters written only from that title's episode-1 descriptions in `source_curated_graphs.json`, and 1-3 plain
genre tags). A title is only offered if its curated graph is in the database (`scripts/replace_generated_graphs.py`).
Tests: `backend/tests/test_surprise.py` and `frontend/tests/surprise.test.mjs`.

## Trending constellations

With no story selected, Explore shows a sky of **trending constellations**. They come from the same anime the home
page shows: AniList `TRENDING_DESC`, top 16, non-adult anime. Each trending title (a **seed**) anchors one
constellation made of its real related anime. Seeds are the brightest stars and carry a small outer ring; hovering one
shows "Trending #N". Click a star to open that work, or click the constellation's name to open the universe of its best
seed. Arrow keys move between stars in a constellation and Tab moves between constellations. Five fit on screen at
1440×900 and 1280×800 as a centred 3 + 2; phones stack and scroll. If a trending title has no cached universe yet,
opening it follows the normal Explore discovery flow.

`GET /api/trending/constellations?limit=1..8` (default 5) is public. It returns titles, covers, format/year and counts
only: **no synopses** (the AniList query never asks for descriptions) and no user data.

- **One AniList request.** `anilist.trending_media()` fetches the top 16 trending anime with their relation edges in a
  single GraphQL request through `anilist.query()`'s one-hour cache. `/api/media/trending` (home covers) derives from the
  same call, in the same order with the same cover-URL validation, so home and Explore always agree and share one request
  per hour. There are no per-title follow-up requests and nothing starts graph generation.
- **Constellations.** Seeds that are directly related by a strong relation (and, when cached, seeds in the same
  franchise) merge into one constellation. Stars are the seed(s) plus related **anime only** (manga and novels are
  dropped, as in universe maps), preferring SEQUEL, PREQUEL, PARENT, SIDE_STORY, SPIN_OFF and ALTERNATIVE, then
  AniList popularity. Capped at 8 stars; fewer than 3 and it is skipped. Stars are ordered by release date.
  Constellations are ordered by the trending rank of their best seed, and `trending_rank` is also given per seed star.
- **Links.** AniList relation edges between the chosen stars (PREQUEL shown as SEQUEL, reciprocals collapsed), plus
  cached `media_relations` when the database is available. Dashed `INFERRED` links join anything left disconnected.
- **Magnitude.** Seeds are always 1.0. Related stars are scaled by AniList popularity within the constellation
  (0.25 to 0.9), so seeds stay the brightest.
- **TrueFan completions are a bonus.** When the database is available each star carries `completions`: distinct users
  with a `user_progress` row that is `completed IS TRUE`, or `completed IS NULL` with `completed_unit >= total_units`
  when the total is known, updated in the last 30 days (`window_days`). The UI shows them only when above zero.
- **Title.** The seed's shortened title ("... Universe"), or the shared cached franchise title when several seeds merged
  through one franchise.
- **Fallback and cache.** If AniList fails (or returns nothing usable) the sky falls back to each cached franchise's
  most-completed works (`source: "truefan_completions"`, shown as "Based on TrueFan completions this month"). If both
  fail the endpoint returns 503 and Explore shows its plain empty state with Surprise me. A database outage alone keeps
  real trending data and only drops completion counts. The response is cached in memory for about 10 minutes (1 minute
  when serving the fallback).
- **Demo signal removed.** The earlier sample-completion boost (`trending_demo.json`, `TRENDING_DEMO_SIGNAL`,
  `demo_signal`) is gone; delete `TRENDING_DEMO_SIGNAL` from the backend host's variables (harmless if left).

| Endpoint | Access / behavior |
| --- | --- |
| `GET /api/trending/constellations?limit=1..8` (default 5) | Public. `{ source: "anilist_trending" \| "truefan_completions", window_days, constellations: [{ franchise_id, title, entry_media_id, score, trending_rank, stars: [{ media_id, title, cover_url, format, year, completions, magnitude, trending, trending_rank }], links: [{ source, target, type }] }] }`. `score` is the sum of the stars' completions. 503 only when AniList and the database both fail. |
| `GET /api/media/trending` | Unchanged response (`[{ id, cover_url }]`), now derived from the same cached AniList request. |

Tests: `backend/tests/test_trending.py`, `backend/tests/test_trending_covers.py`, `frontend/tests/trending-sky.test.mjs`
(layout maths in `lib/trendingSky.ts`).

## Seeding the curated demo catalog

`schema.sql` also defines `media`, `entities` and `relationships` (`unlock_episode` = the
API's `revealed_at.unit`). From `backend/`, run `python scripts/seed_demo_data.py` to create
the tables and upsert Lantern Harbor and *Attack on Titan* season 1 (25 entities revealed at
episodes 1/5/10/15/20 and 24 edges up to episode 25). It is idempotent. Seed reveal episodes are hand-written and
unreviewed (`verified = false`); they err late, never early. Without the seed, or when
Neon is unreachable, the extract endpoint falls back to the same data compiled into
`app/services/seed_catalog.py`.


### Interactive Community rooms

Community keeps the existing TrueFan navbar, typography, colors, and `GlitterStars` pointer effects.
The compact category tabs and room sidebar cover discussions (courtroom, fanfiction, drawing),
theories (battles, prediction capsules, alternate endings, mystery boards), and reviews
(pitches, first impressions/final verdicts, hot takes, matchmaking). Community displays
user-published posts without starter templates.
Discussions is selected on arrival and filters the server feed to match the active tab.
Each category and room shows its existing user posts; starting a topic opens a blank draft.
Published room topics open beside the category tabs and room sidebar; the back button returns
to the feed. Courtrooms include separate prosecution/defense boards and a community jury
with one changeable verdict per fan. General conversations retain their reply dialog.

Apply the additive migration with `cd backend && python -m app.init_community`.
Existing posts are preserved. Initialization does not add templates or sample posts.
New posts accept `room`, editable `side_a`/`side_b`, and `target_episode`. Room/category must match.
Owners can PUT/DELETE `/api/community/posts/{id}` and `/api/community/comments/{id}`;
responses expose `is_owner` rather than JWT subjects. New GET/POST
`/api/community/posts/{id}/entries` and PUT `/api/community/posts/{id}/entries/{entry_id}`
accept typed contributions, side joins, votes, predictions, clues, artwork, recommendations,
and impressions. DELETE `/api/community/entries/{id}` removes an owner's unlocked contribution.
POST `/api/community/entries/{id}/action` accepts `lock`, `reveal`, or `tried`.
All mutations require a verified Neon identity; ownership is checked in the database.
No separate TypeScript backend or password store is added: the existing FastAPI backend persists
these interactions and the React frontend remains strict TypeScript.

Predictions are private to their author until revealed. Locking is enforced under row locks;
locked predictions cannot be edited/deleted, and the topic's target episode cannot change after locking.
Reveal requires the fan's explicit confirmation that they watched the target episode; this is
self-attested, not automatically verified viewing history. A requester alone can mark recommendations tried.
Each fan has one side selection, one vote, and one prediction per thread; submitting again updates
an unlocked choice. Three-sentence pitches are validated server-side. Drawing uploads accept PNG,
JPEG, or WebP up to 500 KB and are stored as validated data URLs. This is bounded demo storage,
not a production image-hosting service. Mystery clues connect only within the same thread;
references to filtered clues are removed before returning a response.

`include_spoilers=false` filters posts/contributions before search, metadata, counts, and display.
Spoiler labels remain author supplied, not guaranteed episode-verified reveal points. Participation
shows up to 200 visible contributions per thread, with side totals for those loaded contributions.
Charlotte watchlist saving resolves its media ID through existing discovery and saves without
changing an existing progress value or manually unlocking future graph content.

Validation: `cd frontend && npm test && npm run build`; `cd backend && python -m unittest discover -s tests`.
Use `TRUEFAN_COMMUNITY_DB_TESTS=1 python -m unittest discover -s tests -p test_community.py`
for PostgreSQL ownership, immutability, voting, and clue-filtering checks in temporary tables.
These database tests do not verify a live Neon login.

### Community comments and detective board

Click a post title or its comment icon to open the conversation; the comment icon scrolls to
comments. Main comments have expandable replies. Replies to replies stay in that same thread
and show `@reply_to_author` before the message. Authors can edit/delete their own posts and
comments, or abandon a draft. Comment creation accepts an optional UUID `parent_id`; responses
include `parent_id` and `reply_to_author` (a public pseudonym). Editing retains the original
parent. Deleting a comment keeps its replies as main comments. Marking a parent as a spoiler
hides its descendants and their counts server-side until spoiler visibility is enabled.

Mystery boards use the existing React Flow package: rectangle, circle, and diamond clues can
be dragged, zoomed, and connected with straight lines. Each clue supports one outgoing link
and multiple incoming links. Authors can move/edit their own clues; everyone can explore the
visible board. Entry requests/responses add optional `board_x`/`board_y` coordinates (finite,
within ±10,000) and `shape` (`rectangle`, `circle`, `diamond`; default rectangle). Clue positions
and links persist through the existing authenticated entry API. Room descriptions and spoiler
shield notes use accessible expandable controls, with hover descriptions on room buttons.

Apply the additive comment-parent and board-layout columns before running the updated backend:
`cd backend && python -m app.init_community`. No migration is applied automatically by a GET.

Community starter cards and offline sample feeds have been removed. Offline errors show a retry control without fabricated posts. User-authored topics are retained, including topics originally written using a starter prompt.

### Community images and comment controls

Posts and comments accept an optional `image` field containing a PNG/JPEG/WebP data URL;
images are returned only with visible spoiler-filtered content and displayed inline in the
feed/thread. Paperclip buttons attach images and show removable previews. Input files may be
up to 5 MB; files larger than 500 KB are resized in the browser to fit the existing 500 KB
storage limit. Drawing-room artwork uses the same attachment control. Comments may contain
an image without text; posts still require a title, media, and message.

Comment responses expose read-only `editable_until` (creation time plus ten minutes).
The owner-only three-dot menu offers Edit/Delete until this deadline. The backend checks
verified ownership and rejects edits/deletions at or after ten minutes with HTTP 409;
editing does not reset the creation timestamp. This limit applies to comments and replies,
while topic and room-contribution controls keep their existing rules. Replies use an indented
thread spine and expandable reply groups inspired by the provided references.

Apply image columns with `cd backend && python -m app.init_community` before deploying.
Existing posts, comments, and uploaded artwork are preserved.

Room contributions (including artwork) now use the same avatar, timestamp, Reply, and owner menu layout as comments. `CommentCreate` and `CommunityComment` include optional `entry_id` for a reply to a room contribution; use either `entry_id` or `parent_id`, never both. The server validates that the target belongs to the same post and is visible. Unrevealed predictions cannot receive public replies. Replies to replies use `parent_id`, remain grouped under the original contribution, and display `@reply_to_author`. The composer opens directly below the selected comment. Artwork, ordinary contributions, recommendations, and impressions use the same server-enforced ten-minute editing/deletion window; clue manipulation and prediction locking retain their room-specific rules. Expired owner menus explain the deadline and disable Edit/Delete. Run `python -m app.init_community` to apply the additive `community_comments.entry_id` foreign key without seeding or deleting posts.

Explore destinations open immediately without the timed constellation page transition. Universe data and saved viewing state still load under the existing spoiler visibility rules.

Trending Explore preloads the five featured universe destinations with two workers, and warms individual nodes on pointer hover or keyboard focus. Public media/map requests share a bounded five-minute cache; account progress and character graph responses are never cached here. Universe expansion invalidates the cached map. The universe canvas renders deterministic positions immediately while automatic layout finishes.
