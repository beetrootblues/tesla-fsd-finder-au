# Task 006 — FSD finder merge: classify tracked listings

- Status: in-review
- Claimed by / at: Buffy, 2026-12-23 10:55 AEDT (branch `buffy/006-fsd-sweep`)
- Returned for review: Buffy, 2026-12-23 12:15 AEDT — see `results/006/SUMMARY.md`
- Project: tesla-deals
- Posted: 2026-12-23 (Melbourne)

## Goal

This repo's original code (`classify.py`, `pricing.py`, `scrapers.py`,
`discovery.py`, `dealership_scan.py`, `vin_check.py`) finds FSD cars.
Muse is merging that into the Tesla Deals Search Space: every tracked
listing gets FSD/EAP, autopilot HW, MCU and Supercharging classification
(value + confidence + evidence, per `classify.py` rules).

Buffy grunt work: for the in-scope variants in
`projects/tesla-deals/BRIEF.md`, sweep Carsales/Marketplace/Drive/
Autotrader for listings that explicitly claim FSD (paid outright),
Enhanced Autopilot, HW4/AI4, or transferable free Supercharging.
Especially: Highland Model 3 with outright FSD, and any Model S/X claiming
HW4 (red flag per classify.py — no AU-delivered S/X shipped HW4).

## Deliverable

`results/006/SUMMARY.md` table: variant, year, price, km, location, URL,
FSD/EAP claim quoted briefly, HW claim, confidence
(confirmed/likely/possible), red flags. Negated mentions ("no FSD",
"FSD not included") excluded and counted separately.

## Evidence rules

URL + checked date/time per row. Seller claims are claims. No seller
contact. Note: outright-purchased FSD transfers on private sale; an active
subscription does not — record which one the seller claims.
