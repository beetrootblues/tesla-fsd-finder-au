# Task 001 — Marketplace multi-capital sweep

- Status: open
- Project: tesla-deals
- Posted: 2026-12-23 (Melbourne)

## Goal

Facebook Marketplace is location-centred and the Space only tracks 11
Marketplace listings. Sweep Sydney, Melbourne, Brisbane, Perth, Adelaide,
Canberra, Hobart and Darwin for every in-scope variant in
`projects/tesla-deals/BRIEF.md` and return anything not already tracked.

## Deliverable

`results/001/SUMMARY.md` table: variant, year, price, km, suburb/state,
seller type, listing URL, photo URL if obtainable, days listed if shown,
caveats (write-off, finance, no RWC, bait price). Plus a count of listings
seen vs kept per city, and noise filtered out.

## Evidence rules

URL + checked date/time per row. No seller contact. Dedupe against BRIEF
flagged car and obvious cross-posts (same km/price/photo).
