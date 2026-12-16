# Tracking Data Investment

## Business problem
Assess an illustrative soccer club’s proposed tracking-data subscription.

## Analytical approach
Audit event-to-frame alignment, revise the reception question to a verified pass-release question, measure the closest opposing player in the same frame and estimate total incremental season-scale cost.

## Findings
Nearest defenders were 1.48 m and 1.57 m from the passers in clips 2 and 3, drawn from the same possession in a six-pass synthetic sample. The original memo estimates $291,460–$366,200 in year one and $290,300–$359,120 annually thereafter, above the existing event feed.

## Decision and limitations
Pass on the annual subscription at the quoted price; request a five-match pilot. Reconsider if at least 95% of eligible passes link to video-checked release frames, the agreed delivery window is met and two coaching decisions are documented. The synthetic sample does not demonstrate causal improvement or production-feed reliability.

## Reproduction
Python 3.13.5. From this project directory, install `requirements.txt`, place authorized inputs in `data/` (or set `SPORTS_DATA_DIR`), then run `analysis.ipynb` from a fresh Python kernel. Generated outputs are local; set `SPORTS_OUTPUT_DIR` to redirect them.

Required input files (not distributed):
- `event_sample.csv`
- `tracking_sample.csv`

## Validation
All code cells completed in a fresh Python process; input hashes, release alignment, two closest distances and cost totals checked.

## Data sources and access
Instructor-generated synthetic match/event sample, not a real vendor feed or a real match. Scenario cost assumptions are illustrative. Input redistribution rights are not verified. See `INPUT_SCHEMA.md`. Original datasets and row-level outputs are deliberately excluded. Public readers need authorized copies to reproduce historical results.

## AI-use note
This is an edited release copy of previously completed analytical work. AI assisted with code portability, documentation structure and local validation. Review original project disclosures for the scope of AI use during the initial analysis.
