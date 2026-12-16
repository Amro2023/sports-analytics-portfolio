# Player Durability Risk

## Business problem
Assess historical availability of pitchers comparable to fictional starter Marcus Steele, rather than individual medical risk.

## Analytical approach
Use nested age, current workload and sustained workload cohorts. Compare next-season innings thresholds and era restrictions; account for repeated pitchers using pitcher-level cluster bootstrap intervals.

## Findings
At 150 innings, the age, workload and sustained-workload cohorts yielded 58.6%, 73.8% and 75.7% availability. At 200 innings, the closest cohorts fell to 44.4% and 48.6%.

## Decision and limitations
Pursue a protected extension conditional on medical review and the independent value case. Consider two guaranteed years plus a third-year club option. These are proposed commercial terms, not optimized contract lengths. Workload shortfalls do not establish injury and one-year base rates cannot establish cumulative multi-year availability.

## Reproduction
Python 3.13.5. From this project directory, install `requirements.txt`, place authorized inputs in `data/` (or set `SPORTS_DATA_DIR`), then run `analysis.ipynb` from a fresh Python kernel. Generated outputs are local; set `SPORTS_OUTPUT_DIR` to redirect them.

Required input files (not distributed):
- `subject_pitcher_history.csv`
- `pitcher_comparable_seasons.csv`

## Validation
All code cells completed in a fresh Python process; source hashes, cohort sizes, 15 independent count checks and status reconciliation passed.

## Data sources and access
Original comparable-data header attributes historical pitching records to the Lahman database via https://github.com/cdalzell/Lahman. The subject history is fictional. Redistribution permissions for the frozen files are not verified. See `INPUT_SCHEMA.md`. Original datasets and row-level outputs are deliberately excluded. Public readers need authorized copies to reproduce historical results.

## AI-use note
This is an edited release copy of previously completed analytical work. AI assisted with code portability, documentation structure and local validation. Review original project disclosures for the scope of AI use during the initial analysis.
