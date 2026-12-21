# Sanctioned tankers in the Danish straits: shadow fleet indicators from AIS

This project joins a year of sampled Danish AIS data (the first 7 days of each month of 2026) to public sanctions lists. It asks three questions about tankers under Russia-related sanctions:

- How many leave the Baltic, and are they loaded?
- Do they switch AIS off or lie beside other tankers more often than other tankers do?
- Where do they call next after a Russian port? This uses Global Fishing Watch port visits.

Project page: `research/shadow-fleet.html` on the portfolio site.

## Scope

- **Tankers only, historical data.** No naval or other military vessels are tracked.
- **Indicators, not proof.** Every result is a sign that calls for a closer look, not proof that any ship broke a rule.

## Main results (84 sample days, 2026)

| Result | Value |
|---|---|
| Tankers under Russia-related sanctions seen in the Danish data | 315 |
| Their transits out of the Baltic (Great Belt and Øresund) | 176, of which 171 loaded (97%) |
| Their share of loaded tanker transits out of the Baltic | 23% |
| AIS gaps per 100 ship-days inside the inner straits | 0.8 for listed tankers, 5.0 for other tankers |
| Possible ship-to-ship transfers involving a listed tanker | 1 of 182 candidates |
| Trips from Russian Baltic ports whose next foreign call was in India | 208 of 343 (61%) |

**A lesson from the first run.** A first version of the dark-gap area reached the Fehmarn Belt, at the edge of Danish receiver coverage. There, listed tankers seemed to go dark 2.5 times as often as other tankers. That came from receiver coverage combined with their preferred route, so the area was tightened. The notebook explains the check.

## Data

| Data | Source | Access |
|---|---|---|
| AIS positions | Danish Maritime Authority, historical AIS (aisdata.ais.dk) | Public, no account |
| Sanctioned vessels | OpenSanctions "sanctions" collection, CC BY-NC 4.0 | Public, no account |
| Port visits | Global Fishing Watch API v3 | Free token for non-commercial use |
| Land and countries | Natural Earth 1:10m land and 1:50m countries | Public domain |

## Run it

1. `pip install -r requirements.txt`
2. Optional, for Section 10: get a free API token from https://globalfishingwatch.org/our-apis/ and save it as `.secrets/gfw_token.txt`, two folders above this project. The notebook reads it from there; never commit it.
3. Run `shadow_fleet.ipynb` from top to bottom.

The AIS download takes about two and a half hours. It saves each day as a small Parquet file in `data/days/` and deletes each 600 MB zip, so a stopped run picks up where it left off. API responses are cached in `data/raw/`.

## Outputs

- `outputs/transits.csv`: every gate crossing, with direction and load.
- `outputs/dark_gaps.csv`: AIS gaps inside the inner straits.
- `outputs/dark_gap_rates.csv`: gap rates for each group of ships.
- `outputs/sts_candidates.csv`: possible ship-to-ship transfers.
- `outputs/declared_destinations.csv`: the most common declared destinations.
- `outputs/gfw_trips.csv`: trips from a Russian port to the next foreign call.
- `outputs/gfw_next_foreign_call.csv`: those trips summed by country.
- `outputs/straits_map.html` and `outputs/trips_map.html`: interactive maps.
- `outputs/fig_*.png`: charts.
