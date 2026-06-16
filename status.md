# Project Status — hai5016-project

**"Cheap Meals Finder"** — an app that helps foreign students in Seoul find cheap
campus-cafeteria meals, via a scraped+LLM-parsed menu database, an FX-rate
cache, and a LangChain agent that answers menu questions. Goal architecture is
defined in [.github/copilot-instructions.md](.github/copilot-instructions.md);
this file tracks how much of it actually exists and what's left to wire up.

## 1. Reference material analyzed

- **camphouse.me article — "Daily cache FX with GitHub Actions"**: tutorial on
  scheduling a Python script with GitHub Actions to fetch FX rates daily and
  cache them in Supabase, using a GitHub Environment for secrets (no
  hardcoded credentials). This is exactly the pattern already implemented in
  this repo for [exchangerates.py](exchangerates.py) +
  [.github/workflows/update-exchange-rates.yml](.github/workflows/update-exchange-rates.yml).
- **github.com/pimatskku/hai5016-project**: this repository itself (`origin`
  remote). Current `master` is clean and up to date with the local working
  copy reviewed below.

## 2. What exists today

### Pipeline stages

| Stage | Script | Status | Schedule |
|---|---|---|---|
| Scrape cafeteria pages → HTML snapshots | [scrape.py](scrape.py) | ✅ working | Daily via [daily-scrape.yml](.github/workflows/daily-scrape.yml) (07:00 KST) |
| Parse HTML snapshots → structured menu rows (Azure GPT-5 mini) | [parse_menu_items.py](parse_menu_items.py) | ✅ script exists, runnable manually | ❌ **not scheduled** — no workflow calls it |
| Cache daily FX rates (KRW → other currencies) | [exchangerates.py](exchangerates.py) | ✅ working | Daily via [update-exchange-rates.yml](.github/workflows/update-exchange-rates.yml) (06:00 KST) |
| Answer menu questions (LangChain agent + Azure OpenAI) | [getmenus.py](getmenus.py) + [final_agent.ipynb](final_agent.ipynb) | ✅ working in notebook | Manual only (no UI, no schedule) |
| User-facing UI (Streamlit, per project brief) | — | ❌ not started | — |
| Weather-based / personalized suggestions, novelty signal, deals | — | ❌ not started (brief only) | — |

### Database (Supabase/Postgres)

Tables defined in [supabase/create_tables.sql](supabase/create_tables.sql) and
[supabase/create_menu_items_table.sql](supabase/create_menu_items_table.sql):

- `campus_menu_sources` — list of cafeteria pages to scrape, `valid` flag, CSS selector per source.
- `scraped_html_snapshots` — raw HTML + SHA-256 hash per scrape, dedup'd so unchanged pages aren't reprocessed.
- `campus_menu_items` — structured menu rows (dish, price, meal type, serving time) extracted by the LLM parser.
- `fx_rates_daily_cache` — one row per currency pair per day, upserted by `exchangerates.py`.
- `user` — auth/profile table (email, preferences, password hash) — **not yet referenced by any script**; likely scaffolding for the future Streamlit app's personalization features.

There's also a leftover `insert_menu_items.sql` in `supabase/` — worth checking whether it's a one-off seed script still needed or stale.

### Other notebooks/scripts of note

- [first_agent.ipynb](first_agent.ipynb), [checkresults.ipynb](checkresults.ipynb), [menuparser.py](menuparser.py) — earlier prototypes/experiments, partially superseded by `getmenus.py` + `final_agent.ipynb` + `parse_menu_items.py` (per commit history, e.g. "Merge getmenus.py and final_agent.ipynb from sqlagent"). Worth a pass to confirm what's dead code vs. still useful. (`testapi.py` was already removed — see below.)

## 3. Environment variables — gaps found

Your `.env` currently has:

```
AZURE_OPENAI_API_KEY
AZURE_OPENAI_ENDPOINT
AZURE_OPENAI_DEPLOYMENT_NAME
SUPABASE_CONNECTION_STRING
```

But [.example.env](.example.env) lists a **different** naming convention
(`AZURE_FOUNDRY_ENDPOINT` / `AZURE_FOUNDRY_MODEL` / `AZURE_FOUNDRY_API_KEY`,
`SUPABASE_URL` / `SUPABASE_KEY`), which only `testapi.py` actually reads. The
rest of the live code (`final_agent.ipynb`, `getmenus.py`,
`parse_menu_items.py`) reads `AZURE_OPENAI_*`, which matches what you already
have — good. But a few things are still missing for the full pipeline to run:

| Variable | Needed by | In your `.env`? |
|---|---|---|
| `AZURE_OPENAI_API_KEY` / `_ENDPOINT` / `_DEPLOYMENT_NAME` | `final_agent.ipynb`, `parse_menu_items.py` | ✅ |
| `SUPABASE_CONNECTION_STRING` | `scrape.py`, `getmenus.py`, `exchangerates.py`, `parse_menu_items.py` | ✅ |
| `EXCHANGE_RATE_API_KEY` | `exchangerates.py` | ❌ missing — required to fetch fresh rates (cache reads will silently no-op without it) |
| `SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY`/`SUPABASE_ANON_KEY` | `parse_menu_items.py` PostgREST fallback path | ❌ missing (optional if you stick to `SUPABASE_CONNECTION_STRING` everywhere) |
| `OPENWEATHER_API_KEY` | future weather-based suggestions (not implemented yet) | ❌ missing, not currently needed |
| `AZURE_FOUNDRY_*` | none — was only used by `testapi.py`, now deleted | n/a |

**Done**: `EXCHANGE_RATE_API_KEY` has been added to `.env`. `testapi.py` was
deleted (it was a legacy smoke-test script, superseded by `parse_menu_items.py`,
not imported anywhere else — confirmed via repo-wide grep).

⚠️ Note: your local `.env` contains a live Azure API key and a Supabase
connection string with a plaintext DB password. It's correctly gitignored
and has never been committed — just be careful not to paste its contents
into chats, issues, or screenshots, and rotate the Supabase DB password if it
is ever exposed.

## 4. Plan to settle things up

1. **Verify Supabase schema is live**: run the three SQL files in
   `supabase/` against your Supabase project (SQL editor or `psql`) if not
   already applied — `create_tables.sql` is explicitly marked
   "for context only," so check column/constraint correctness before
   executing it as-is.
2. **Add the missing secret**: get an `EXCHANGE_RATE_API_KEY` and add it to
   `.env` locally, and as a GitHub Actions secret in the `dev-prod`
   environment (Repo → Settings → Environments → `dev-prod` → Secrets).
3. **Add remaining GitHub Action secrets** for the existing two workflows
   (`daily-scrape.yml`, `update-exchange-rates.yml`): `SUPABASE_CONNECTION_STRING`
   and `EXCHANGE_RATE_API_KEY` under the `dev-prod` environment.
4. **Smoke-test locally** before relying on the schedule:
   ```bash
   uv sync
   uv run python scrape.py
   uv run python parse_menu_items.py   # check its --help / args first
   uv run python exchangerates.py
   ```
5. **Schedule the parser**: `parse_menu_items.py` has no workflow yet, so
   scraped snapshots pile up unparsed. Add a third workflow
   (`.github/workflows/parse-menu-items.yml`) that runs after the scrape
   workflow each morning (e.g. 07:30 KST), reusing the same `dev-prod`
   environment and secrets, plus `AZURE_OPENAI_*`.
6. **Decide fate of remaining prototype files**: `first_agent.ipynb`,
   `menuparser.py`, `checkresults.ipynb` — confirm whether each is superseded
   by `getmenus.py`/`final_agent.ipynb`/`parse_menu_items.py` and remove or
   archive what's dead. (`testapi.py` already removed.)
7. **Build the Streamlit UI** (per the project brief) on top of `getmenus.py`'s
   `get_menu` tool and the same agent pattern in `final_agent.ipynb`, so users
   can ask questions interactively instead of editing a notebook cell.
8. **Implement the `user` table's purpose**: currently unused by any script —
   wire it up once personalization (dietary prefs, budget, home country) is
   in scope, or remove it if out of scope for now.
9. **Optional next-iteration features** from the brief, not yet started:
   USD/local-currency price display using `fx_rates_daily_cache`,
   weather-based suggestions (`OPENWEATHER_API_KEY`), meal novelty/rarity
   scoring, scheduled personalized report generation/delivery.
