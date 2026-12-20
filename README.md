# TrueFan

Ever looked up a character just to remember their name and found out how they die?

TrueFan is an interactive character map for anime. Pick a series and the last episode you finished, then explore who’s who and how they’re connected. As you watch more episodes, the map fills in.

[Try TrueFan](https://www.truefan.dev/) · [Explore the three-episode demo](https://www.truefan.dev/explore?media=lantern-harbor&progress=1&view=characters&from=surprise)

![TrueFan home page with an anime search box surrounded by series artwork](docs/screenshots/truefan.png)

## How TrueFan handles spoilers

Knowing two characters exist doesn’t mean you know they’re related. That’s why TrueFan tracks **when each connection is revealed** separately from when each character first appears.

In *Lantern Harbor*, a short mystery we made for the demo, you meet Sol in episode 1. You learn he’s a member of the Lightkeepers in episode 2. Rewind to episode 1 and Sol stays on the map, but the Lightkeepers and his membership disappear.

The [FastAPI backend](backend/app/services/graph.py) filters the graph before sending it to the browser. It picks the latest description available at your episode and includes a connection only when the connection itself and both ends are visible.

For real shows, coverage varies. Automatically generated maps can get the episode wrong, so they may still contain spoilers.

## Run the demo locally

The three-episode *Lantern Harbor* demo works without an account, database, or API keys. You’ll need Python 3.11+, Node.js 22.12+, and npm. Start each terminal in the repository root.

**Terminal 1 — API**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Terminal 2 — Web app**

```bash
cd frontend
cp -n .env.example .env
npm ci
npm run dev
```

Open [Lantern Harbor at episode 1](http://localhost:3000/explore?media=lantern-harbor&progress=1&view=characters&from=surprise). Select Sol, advance to episode 2, then go back to episode 1 to see the map change.

## Explore the code

- [Frontend](frontend/src) — React, TypeScript, and Tailwind CSS for the interface, with React Flow for the interactive maps.
- [Backend](backend/app) — Python and FastAPI for anime discovery through AniList, graph filtering, and saved progress in Neon Postgres.
- [Graph tests](backend/tests/test_graph.py) — Check each episode boundary and catch connections that would give away a hidden character or object.

See the [implementation guide](docs/IMPLEMENTATION.md) for the API and database schema, [graph generation](docs/automated-graph-generation.md) for how episode summaries become maps, and [development notes](docs/development.md) for account setup, tests, and deployment.
