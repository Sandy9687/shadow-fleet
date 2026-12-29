# Sanctioned tankers in the Danish straits and the Black Sea

Every day of Danish AIS data from 24 February 2022 to 22 December 2026 (1,763 days), joined to public sanctions lists, plus every merchant ship leaving a Russian port on all five of Russia's seas, followed to its next foreign port with Global Fishing Watch port visits. It asks four questions:

- How many tankers under Russia-related sanctions leave the Baltic, and are they loaded?
- Do they switch AIS off or lie beside other tankers more often than other tankers do?
- Where do they call next after a Russian port?
- How big a part of all ships leaving Russia are they, and how does the Black Sea compare with the Baltic?

Project page: https://sandy9687.github.io/research/shadow-fleet.html

## Scope

- **Tankers in the Danish straits and merchant ships at Russian ports, historical data.** Naval and other military vessels are not part of the results.
- **Indicators, not proof.** Every result is a sign that calls for a closer look, not proof that any ship broke a rule.
- **No ship is named in the all-ships outputs.** Only totals by sea, year, port and country are written.

## Main results

| Result | Value |
|---|---|
| Different tankers that left the Baltic while already under Russia-related sanctions | 354, in 1,063 transits, 97% loaded |
| Share of loaded tanker transits out of the Baltic by tankers already listed | 0% in 2022 and 2023, 12% in 2025, 22% in 2026 |
| Share by tankers that are on a list today, whenever listed | 19% to 30% in every year |
| AIS gaps per 100 ship-days inside the inner straits | 1.7 for Russia-listed tankers, 5.2 for other tankers |
| Possible ship-to-ship transfers with a tanker already listed | 3 of 3,406 candidates |
| Departures from Russian ports to a foreign port, all merchant ships | 111,897 by 9,551 ships |
| Share of those departures by ships already listed, 2026 | Baltic 9.0%, Black Sea 3.6%, Arctic 10.2%, Pacific 6.6%, Caspian 19.6% |
| Next country for listed ships leaving the Baltic | India, 403 departures by 177 ships |
| Russian Black Sea port calls per day, July to December 2026 | 13% of the same months of 2025 (Russian Baltic ports 107%, other Black Sea countries 91%) |

The 2026 Black Sea fall is specific to Russian ports. Port visits cannot tell a real fall in calls from ships going silent on AIS near Russia's coast, so those months are treated as a gap in the record.

**A lesson from the first run.** A first version of the dark-gap area reached the Fehmarn Belt, at the edge of Danish receiver coverage. There, listed tankers seemed to go dark 2.5 times as often as other tankers. That came from receiver coverage combined with their preferred route, so the area was tightened. The notebook explains the check.

## Data

| Data | Source | Access |
|---|---|---|
| AIS positions | Danish Maritime Authority, historical AIS (aisdata.ais.dk) | Public, no account |
| Sanctioned vessels | OpenSanctions "sanctions" collection, CC BY-NC 4.0 | Public, no account |
| Port visits and vessel identities | Global Fishing Watch API v3 | Free token for non-commercial use |
| Land and countries | Natural Earth 1:10m land and 1:50m countries | Public domain |

## Run it

1. `pip install -r requirements.txt`
2. For Sections 10 to 12, get a free API token from https://globalfishingwatch.org/our-apis/ and save it as `.secrets/gfw_token.txt`, two folders above this project. The notebook reads it from there; never commit it.
3. Run `shadow_fleet.ipynb` from top to bottom.

The AIS step reads about 1.1 TB over the network, about a day with one download at a time, and keeps about 0.7 GB on disk in `data/days/`. Every step saves its results, so a stopped run picks up where it left off. API responses are cached in `data/raw/`. With the data on disk, the whole notebook runs in about an hour.

## Outputs

- `outputs/transits.csv`: every gate crossing, with direction, load and sanctions status at the time.
- `outputs/outbound_loaded_by_month.csv`: loaded transits out of the Baltic by month and status.
- `outputs/dark_gaps.csv` and `outputs/dark_gap_rates.csv`: AIS gaps inside the inner straits.
- `outputs/sts_candidates.csv`: possible ship-to-ship transfers.
- `outputs/declared_destinations.csv`: the most common declared destinations.
- `outputs/gfw_trips.csv` and `outputs/gfw_next_foreign_call.csv`: trips by sanctioned tankers from a Russian port to the next foreign call.
- `outputs/all_ships_by_sea_year.csv`, `outputs/all_tankers_by_sea_year.csv`, `outputs/all_ships_next_country.csv`: every merchant departure from Russia, in totals.
- `outputs/baltic_black_sea_monthly.csv`, `outputs/baltic_black_sea_tankers_by_year.csv`, `outputs/black_sea_2026_check.csv`: the Baltic and Black Sea comparison and the 2026 check.
- `outputs/straits_map.html`, `outputs/trips_map.html`, `outputs/russia_departures_map.html`: interactive maps.
- `outputs/fig_*.png`: charts.
