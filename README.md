# Sofascore Scraper + Analytics

PSL (South African 1st division) data stored for the purpose of large scale analysis is largely not available anywhere on the internet unless you are able to pay for access to an api. I built this to gather football match event data and store it for the purpose of analysis in Python. Using this tool I was able to gather and store all available player data for the PSL on Sofascore in a Neon cloud database. Using the scraped data I performed analysis on players comparing thousands of data points across multiple seasons.

It has two Jupyter notebooks:

| Notebook | What it does |
|---|---|
| `sofascore_scraper.ipynb` | Scrapes match data, odds, team stats and player stats from Sofascore and stores it in a free cloud Postgres database |
| `sofascore_analytics.ipynb` | Turns that data into charts, player reports and comparisons |

No data is included. You use your own database.

## Requirements

- Python 3.9+
- Google Chrome
- A Postgres database (local or hosted)

```bash
pip install jupyterlab pandas numpy matplotlib jinja2 sqlalchemy psycopg2-binary patchright adjustText
```

`adjustText` is optional and only tidies chart labels.

## Database connection

Set `DATABASE_URL` before starting Jupyter. If it isn't set, the notebooks ask for it in a hidden prompt.

```bash
# macOS / Linux
export DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DBNAME"

# Windows PowerShell
$env:DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DBNAME"
```

## 1. Scrape

Edit the settings cell, then run all three code cells in order.

| Setting | Meaning |
|---|---|
| `TOURNAMENT_ID` | Sofascore tournament ID |
| `SEASON_IDS` | List of Sofascore season IDs |
| `START_ROUND`, `END_ROUND` | Rounds to scrape |
| `MIN_INTERVAL` | Minimum seconds between requests |

Try a single round first. Matches already saved are skipped, so you can stop and rerun.

Before you run it:

- **On Windows it closes all open Chrome windows**, so save your work first.
- It updates the database schema on each run. Duplicate columns can be merged or dropped, and duplicate player rows deleted. Back up an existing database first.
- If Sofascore returns a 403, the scraper retries for up to 3 minutes and then stops.
- The browser profile is saved in `sofascore_profile/`. It holds cookies, so never commit it.
- The storage report at the end assumes a 1 GB limit and 240 matches per season.

## 2. Analyse

Run `sofascore_analytics.ipynb` from top to bottom.

| Setting | Default | Meaning |
|---|---|---|
| `SEASON` | `None` | One season for the charts, or all of them |
| `MIN_MINUTES` | `None` | Minutes needed to qualify, automatic if `None` |
| `MIN_SPLIT` | `4` | Matches needed as favourite and as underdog |
| `LABELS` | `12` | Players labelled per chart |

You get:

- **Charts** covering chance creation, finishing, progression, defending, goalkeeping, passing, physical output and team luck.
- **Underlying Impact Index**, a position-adjusted score that ignores goals, assists and ratings.
- **Scout reports** for any player, with recent form and percentiles.
- **Comparisons** between players and seasons.

```python
player_report("Salah", last_n=8)
compare(["Smith", "Jones"], season="latest")
leaders("Interceptions", pos="DEF", season="latest")
```

Use names that exist in your database. What you can analyse depends on which stats Sofascore provides for your league. Charts with missing data are skipped.

## How to read the numbers

- Small samples are pulled toward the position average.
- Percentiles and the Index compare players within the same position.
- Treat results from only a few matches with caution.

## Disclaimer

This project is not affiliated with Sofascore. Check their terms of service and your local laws before scraping, and don't republish their data.
