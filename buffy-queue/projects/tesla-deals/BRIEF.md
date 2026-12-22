# Tesla deals — research brief

Goal: find Australian used Teslas priced below market/book value, feeding the
Tesla Deals Search Space (daily refresh ~7:15am Melbourne). Muse owns the
Space and final judgement; Buffy supplies listing research and evidence.

## In-scope variants (nothing else)

- 2022–2023 Model 3 combined: Long Range, Performance. No RWD.
- 2024+ Highland Model 3: Premium RWD (incl. plain RWD badge), Long Range
  AWD, Performance.
- Facelift Model S 2016+: 85/100 kWh only (85, 85D, P85D, 100D, P100D, later
  100 kWh Long Range/Performance). Exclude 60/70/75/90 incl. P90D.
- Model X 2016+: 100D, P100D, later 100 kWh Long Range/Performance.
  Model X never had 85 kWh. Exclude 75/90.
- Independent pre-facelift Model S section (own benchmarks): P85D Ludicrous
  (incl. documented P85D→P90D Ludicrous upgrades), P85D Insane/Insane+,
  P85/P85+, RWD 60/70/85. Hard filter: only cars with explicit evidence of
  rear/Large Drive Unit replacement, LDU rebuild, coolant delete/bypass,
  Rev U (-U) unit, or rotor-seal/bearing overhaul. Grade A = invoice/part
  number sighted; Grade B = seller explicitly states it. No evidence = exclude
  (count them, do not list them). Ludicrous needs the 90 kWh upgrade; a
  claimed P85D Ludicrous on 85 kWh is a red flag. Insane ≠ Ludicrous.

## Sources

Carsales public pages (no official public API — do not sign up for scrapers),
Facebook Marketplace (location-centred: sweep multiple capitals), Drive,
Autotrader/CarsGuide, Tesla used inventory, Pickles/Grays/Manheim/RR
Auctions, dealer sites. Deduplicate same car across sources (VIN/rego/km/
price/photo match) into one row with all source links.

Filter Marketplace noise: Model Y, 2022–23 Model 3 RWD, rentals, wrecking/
parts, finance-only, bait prices. Flag WOVR/write-off, finance owing, no RWC,
interstate rego where known. Summarise seller text; never paste it verbatim.

## Ranking

Estimated drive-away vs comparable-variant median benchmark adjusted for year
and km, cross-checked against RedBook ranges and Carsales/Drive indicators.
Record: advertised price + basis, est. drive-away, benchmark, $ and % below,
year, variant, km, location/state, seller type, days listed, price history,
source links, last-checked time, caveats.

## Flagged car (do not lose)

2015 Model S P85D, Carsales SSE-AD-21073853, $33,900 excl. govt charges,
166,856 km, QLD private. Seller claims: rear drive units replaced Aug 2022,
coolant delete, 90 kWh battery fitted 18 May 2021, lifetime free
Supercharging, MCU2/HW3, CCS retrofit, Insane/Insane+ (not Ludicrous).
Grade B. Open checks: Supercharging transferability, who did coolant delete,
drive-unit revision, battery degradation basis, air suspension, interstate
transport + VIC rego costs.

## Hard rules

No seller contact, offers, purchases, signups or spend. No personal details.
Evidence or NOT FOUND. Australian spelling, AUD.
