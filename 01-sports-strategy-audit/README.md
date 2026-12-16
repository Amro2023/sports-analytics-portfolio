# Sports Strategy Audit

## Business problem
Audit a recommendation to increase Charlotte’s three-point attempts by approximately eight per game.

## Analytical approach
Compare raw and pace-adjusted attempt volume, shooting efficiency and team wins; reconstruct the selected January window.

## Findings
Three-point attempts per game produced an R² of 0.0035, while pace-adjusted attempts per 100 possessions produced an R² of approximately 0.0001. Three-point percentage explained about 48% of the variation in team wins in this one-season sample. Charlotte’s selected January window had 40.42 attempts per game versus 38.17 across the season, but scoring was nearly identical (115.25 versus 115.33 points per game).

## Decision and limitations
Reject the blanket +8 attempt target and focus on preserving shot quality and efficiency. Any increase in volume should be incremental and conditional on maintaining offensive efficiency. The findings are associative rather than causal and do not estimate an intervention effect.

## Reproduction
Python 3.13.5. From this project directory, install `requirements.txt`, place authorized inputs in `data/` (or set `SPORTS_DATA_DIR`), then run `analysis.ipynb` from a fresh Python kernel. Generated outputs are local; set `SPORTS_OUTPUT_DIR` to redirect them.

Required input files (not distributed):
- `team_game_logs.csv`
- `team_season_summary.csv`

## Validation
All code cells completed in a fresh Python process. Recomputed regression and pace/efficiency analysis; compare the result with the original memo.

## Data sources and access
Original 2021–22 NBA team game logs and season summary; source provenance/redistribution rights not established from the available files. See `INPUT_SCHEMA.md`. Original datasets and row-level outputs are deliberately excluded. Public readers need authorized copies to reproduce historical results.

## AI-use note
This is an edited release copy of previously completed analytical work. AI assisted with code portability, documentation structure and local validation. Review original project disclosures for the scope of AI use during the initial analysis.
