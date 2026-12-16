# Player Contract Valuation

## Business problem
Assess the 2018–19 Sacramento Kings roster’s contract value using a performance and salary comparison.

## Analytical approach
Match the frozen salary ledger to advanced performance statistics. Model value above replacement with VORP and the provisional $7.965M per VORP conversion; compare alternative cost-per-win assumptions and Win Shares efficiency.

## Findings
Buddy Hield generated approximately $17.7M modeled surplus and ranked first across three valuation assumptions. All 19 salary records matched. Seven multi-team players have unprorated salaries compared against Sacramento-only performance. Aggregate estimates ranged from −$53.2M to −$4.1M.

## Decision and limitations
Use rankings to prioritize contract reviews, with separate consideration given to trades, playing time, player development and contract structures. Surplus is a modeled estimate, not actual profit, loss or verified market value. Reconcile team-specific payroll obligations before definitive judgments about traded players.

## Reproduction
Python 3.13.5. From this project directory, install `requirements.txt`, place authorized inputs in `data/` (or set `SPORTS_DATA_DIR`), then run `analysis.ipynb` from a fresh Python kernel. Generated outputs are local; set `SPORTS_OUTPUT_DIR` to redirect them.

Required input files (not distributed):
- `nba_roster_identification - nba_roster_identification.csv`
- `nba_salaries_frozen - nba_salaries_frozen.csv`
- `nba_2018_19_advanced_raw.csv`

## Validation
All analytical code cells completed in a fresh Python process. Used the existing frozen performance snapshot, corrected initialization and output paths, and removed classroom packaging cells. All 19 contracts and reported top surplus, traded-player caveat and 0.702 metric correlation reconciled.

## Data sources and access
Basketball-Reference 2018–19 advanced statistics (https://www.basketball-reference.com/leagues/NBA_2019_advanced.html), original frozen roster and salary ledger, and the historical cost-per-win proxy referenced in the analysis. Input redistribution rights are not verified. See `INPUT_SCHEMA.md`. Original datasets and row-level outputs are deliberately excluded. Public readers need authorized copies to reproduce historical results.

## AI-use note
This is an edited release copy of previously completed analytical work. AI assisted with code portability, documentation structure and local validation. Review original project disclosures for the scope of AI use during the initial analysis.
