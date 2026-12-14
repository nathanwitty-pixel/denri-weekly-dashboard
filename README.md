# Denri Weekly Dashboard (IT copy)

A Streamlit app with 7 pages: Weekly Report, Current Performance, Product Performance,
New Products, Timed Offers, Self-made vs Running Combos, Bags On vs Off Offer.
No login: every page opens for anyone who can reach the app.

Read docs/it-handover.html first (open it in a browser). It covers the data sources,
secrets, deploy steps, refresh times and troubleshooting.

## Run it

1. Install Python 3.11 or newer.
2. `python -m pip install -r requirements.txt`
3. Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and fill in the values.
4. `python -m streamlit run weekly_dashboard.py` (opens on port 8502).

## Test it

`python -m pytest`

## Layout

| Path | What it is |
|---|---|
| weekly_dashboard.py | Entry point: starts streamlit_app.py with the 7-page view |
| streamlit_app.py | The app: menu, page frames, refresh |
| dashboard_pages.json | The page list: each page's HTML file and the scripts that rebuild it |
| generators/ | One script per page: reads Odoo / Sheets / Supabase, writes html/*.html |
| lib/ | Shared code: database, markets, targets, Weekly Report slides |
| sql/ | SQL the generators run on the Odoo database (read-only) |
| html/ | The built pages (the app shows these) |
| data/ | Saved history and settings files the generators read and write |
| assets/ | Shared page scripts and styles |
| tests/ | pytest tests |
| docs/ | Handover guide and page specs |
