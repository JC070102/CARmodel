# CAR Index data

Published data behind the CAR Index at [jtesports.com](https://jtesports.com). CAR (Contribution Above Replacement) is a league-relative rating of individual players in professional League of Legends. Method: [What is CAR?](https://jtesports.com/what-is-car)

## Files

| File | Contents |
| --- | --- |
| `site_players.csv` | One row per player season, 2023 to 2026, with rating components |
| `site_teams.csv` | Team season totals and records |
| `history_players.csv` | Player career history and projections |
| `archive/` | Earlier exports, not used by the site |

The site loads the three top-level CSVs directly from the `main` branch, so their names and locations must stay as they are.

## Reading the data

- The `WAR` columns hold CAR values. CAR is a score on its own scale, not a count of wins.
- Ratings are computed within each league and year. Do not compare them across leagues.

Source match data: [Oracle's Elixir](https://oracleselixir.com).
