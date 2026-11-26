# FlyMonth Flight Price Index

Open dataset of the **lowest round-trip airfare found per route**, with the departure date of that fare, how many fares were observed and when the data was captured. Published by [FlyMonth](https://flymonth.com/en/), a free flight comparison site that shows the cheapest month to fly on each route.

- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to use, share and adapt with attribution.
- **Latest file:** [`data/flight-price-index.csv`](data/flight-price-index.csv)
- **Weekly snapshots:** [`data/history/`](data/history/) (one file per week, named by date)
- **Live version and charts:** https://flymonth.com/en/data/flight-price-index/
- **Update frequency:** this repository refreshes every Monday. The site refreshes fares every hour.

## What is in the file

| Column | Meaning |
| --- | --- |
| `origin_code`, `destination_code` | IATA city codes (for example `NYC` covers JFK, EWR and LGA) |
| `origin_city`, `destination_city` | City names in English |
| `lowest_round_trip_usd` | Lowest round-trip fare observed for the route, per person, in US dollars |
| `departure_date` | Departure date of that fare |
| `fares_count` | Number of fares observed for the route in the current window |
| `updated_at` | When the route was last captured (UTC) |
| `source`, `license` | Attribution fields |

When first published (November 26, 2026) the file had 424 routes. Sample from that day, cheapest first:

| Route | Lowest round trip (USD) | Departure | Fares observed |
| --- | ---: | --- | ---: |
| London → Dublin | 33 | 2026-12-10 | 41 |
| Barcelona → Rome | 33 | 2027-01-12 | 120 |
| London → Madrid | 34 | 2027-01-16 | 62 |
| Las Vegas → San Francisco | 35 | 2027-01-16 | 8 |
| San Francisco → Las Vegas | 36 | 2027-01-09 | 15 |
| Dublin → London | 37 | 2026-12-05 | 28 |
| Barcelona → London | 37 | 2026-12-08 | 90 |
| Frankfurt → London | 38 | 2027-01-24 | 108 |
| Los Angeles → San Francisco | 40 | 2027-01-07 | 35 |
| London → Barcelona | 41 | 2026-12-05 | 95 |
| Madrid → London | 41 | 2026-12-14 | 73 |
| Rome → Barcelona | 42 | 2027-01-12 | 141 |

## How the data is collected

- Fares are **recent cached fares from booking partners** (Aviasales data via Travelpayouts), not live quotes. A fare can change or sell out.
- Only fares **seen in the last 14 days** with a future departure date are kept. Older observations are removed.
- Each route is a pair of metropolitan areas, round trip, economy, one adult.
- A leg reported as nonstop is only treated as nonstop if its flight time is physically plausible for the distance.
- Full method: https://flymonth.com/en/methodology/

## How to cite

> FlyMonth Flight Price Index, https://flymonth.com/en/data/flight-price-index/ (CC BY 4.0), retrieved YYYY-MM-DD.

## Related pages

- Cheapest month to fly, by route: https://flymonth.com/en/flights/
- Lowest fares by airline: https://flymonth.com/en/airlines/
- Guides and weekly fare reports: https://flymonth.com/en/guides/ and https://flymonth.com/en/news/
- Machine-readable site summary: https://flymonth.com/llms.txt

## Quick start

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/ignacio732/flymonth-flight-price-index/main/data/flight-price-index.csv")
print(df.sort_values("lowest_round_trip_usd").head(10))
```

Questions or corrections: https://flymonth.com/en/contact/
