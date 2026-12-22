# You Pay. You’re Excluded. And the Money Arrives Just Before the Vote.

Data and analysis behind the Fulkrum Labs data story on India's state cash-transfer schemes.

**Read the story:** https://www.fulkrumlabs.com/data-stories/disqualified-for-paying-tax/

## What is here

| Path | What it is |
|---|---|
| `analysis.ipynb` | Recomputes every number in the story and checks it against the data |
| `data/prs_table14.csv` | State-wise unconditional cash transfers, 2026-27 BE (PRS, Table 14) |
| `data/cag_monthly.csv` | CAG Monthly Key Indicators, cumulative to Oct/Nov 2026 |
| `data/event_timeline.csv` | 34 dated scheme events: announcements, payments, Model Code, polling |
| `data/election_calendar.csv` | Assembly terms and expected poll years (ECI) |
| `data/scheme_registry.csv` | Flagship schemes by state |
| `data/scheme_registry_full.csv` | Wider 343-scheme registry, with verification status per row |
| `data/sources.csv` | Every source, with URL |

## Run it

```bash
pip install -r requirements.txt
jupyter lab analysis.ipynb
```

## How sure we are

Every row carries a verification status. *Primary* means a government document. *As reported* means a credible secondary source, attributed in the story. Held claims (for example Maharashtra's audit figures) are not used.

## Credits and licence

Compiled by Fulkrum Labs, the applied AI research lab of Seven Billion. Underlying figures belong to their original publishers (PRS Legislative Research, CAG, ECI, state governments and the news organisations listed in `data/sources.csv`); please cite them. Our compilation and code may be reused with attribution to Fulkrum Labs.
