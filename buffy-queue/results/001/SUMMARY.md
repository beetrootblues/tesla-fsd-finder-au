# Task 001 — Marketplace multi-capital sweep (result)

- Status: in-review (PR opened by Buffy)
- Project: tesla-deals
- Sweep window: 2026-12-23 10:24–10:38 AEDT (Melbourne)
- Confidence: **Unverified** — all rows are seller claims read from public Facebook Marketplace pages; Muse to verify before use.
- Raw captures: `raw/feed-captures.md`

## What was done

Logged-out Facebook Marketplace category feeds were read for each capital
(Model 3, Model S, Model X, and the generic Tesla feed where a model page
failed). Every listing in the captured feeds was classified against
`projects/tesla-deals/BRIEF.md`:

- **Kept** = in-scope variant confirmed from feed title or item page.
- **Possible** = year is in range but the variant is not stated on the
  logged-out page (2022–23 Model 3 non-AWD, Model S/X without trim). Needs a
  seller question or a trim check before it can be kept.
- **LDU-gated** = pre-facelift Model S; belongs to task 003, not kept here.
- **Noise** = Model Y, out-of-range year, confirmed RWD/standard-range
  2022–23 Model 3, 90 kWh S/X, bait prices, write-offs, other makes.

## Counts per city

| City | Feed pages read | Listings seen (distinct) | Kept | Possible | LDU-gated | Noise |
|---|---|---:|---:|---:|---:|---:|
| Sydney | model-3, model-x, tesla (model-s page returned no listings) | 42 | 2 | 10 | 0 | 30 |
| Melbourne | model-3, model-x (model-s page empty) | 39 | 4 | 13 | 0 | 22 |
| Brisbane | model-3, model-s, model-x | 61 | 5 | 14 | 1 | 41 |
| Perth | model-3, model-s (model-x page truncated before listings) | 29 | 3 | 11 | 1 | 14 |
| Adelaide | model-3, model-s, model-x | 35 | 1 | 5 | 0 | 29 |
| Canberra | `canberra-act/tesla` | 24 | 3 | 3 | 0 | 18 |
| Hobart | `hobart-tas/tesla` | 12 | 1 | 1 | 0 | 10 |
| Darwin | `darwin-nt/tesla-model-3` | 1 | 0 | 1 | 0 | 0 |
| **Total** | | **243** | **19** | **58** | **2** | **164** |

## Kept — in-scope listings (19)

All are Facebook Marketplace item URLs of the form
`https://www.facebook.com/marketplace/item/<id>/`. Seller type: private
Marketplace listing (Facebook does not show a dealer/private field; no
dealer badges seen). Prices are asking prices in AUD, as displayed.

| # | City / state | Variant | Year | Price (AUD) | km | Suburb / state | Days listed | Item ID / URL | Caveats |
|---|---|---|---:|---:|---|---|---|---|---|
| 1 | Sydney NSW | Model X 100D Long Range (7 seater) | 2020 | $76,000 | not shown | Sydney, NSW | not shown | [1617506773103188](https://www.facebook.com/marketplace/item/1617506773103188/) | Trim stated in feed title; km not visible logged-out |
| 2 | Sydney NSW | Model 3 AWD (Long Range or Performance) | 2022 | $39,500 | not shown | Sydney, NSW | not shown | [1686513929277579](https://www.facebook.com/marketplace/item/1686513929277579/) | Feed title says "awd"; both AWD trims are in scope |
| 3 | Melbourne VIC | Model 3 RWD (Highland) | 2024 | $49,990 | not shown | Melbourne, VIC | 10 weeks | [1840505153611906](https://www.facebook.com/marketplace/item/1840505153611906/) | Item page: "2024 Tesla Model 3 Rear-Wheel Drive"; km not shown |
| 4 | Melbourne VIC | Model 3 (Highland) | 2024 | $47,000 | not shown | Melbourne, VIC | not shown | [1749272836819895](https://www.facebook.com/marketplace/item/1749272836819895/) | Trim not stated; 2024 = Highland, all trims in scope |
| 5 | Melbourne VIC | Model 3 (Highland) | 2025 | $49,000 | not shown | Melbourne, VIC | not shown | [1218964570796236](https://www.facebook.com/marketplace/item/1218964570796236/) | Trim not stated |
| 6 | Melbourne VIC | Model 3 Long Range | 2023 | $45,999 | not shown | Melbourne, VIC | not shown | [1232020212295969](https://www.facebook.com/marketplace/item/1232020212295969/) | Trim stated in feed title; price high for a 2023 LR |
| 7 | Brisbane QLD | Model 3 (Highland) | 2024 | $34,000 | not shown | Brisbane, QLD | not shown | [1143634414793907](https://www.facebook.com/marketplace/item/1143634414793907/) | Low price for a 2024 Highland — check for damage/write-off/finance |
| 8 | Brisbane QLD | Model 3 (Highland) | 2024 | $45,000 | not shown | Brisbane, QLD | not shown | [2384605892066877](https://www.facebook.com/marketplace/item/2384605892066877/) | Trim not stated |
| 9 | Brisbane QLD | Model 3 (Highland) | 2024 | $45,000 | not shown | Brisbane, QLD | not shown | [1793879845226463](https://www.facebook.com/marketplace/item/1793879845226463/) | Trim not stated; separate item ID from #8 |
| 10 | Brisbane QLD | Model 3 Performance (Highland) | 2024 | $66,990 | 21,500 km | Brisbane, QLD | 1 week | [1157463243937516](https://www.facebook.com/marketplace/item/1157463243937516/) | Item page: grey, 21,500 km, "2024 Tesla Model 3 Performance" |
| 11 | Brisbane QLD | Model 3 (Highland) | 2024 | $36,000 | not shown | Brisbane, QLD | not shown | [1202047215814369](https://www.facebook.com/marketplace/item/1202047215814369/) | Feed title "2024 Tesla 3"; low-ish price — check condition |
| 12 | Perth WA | Model 3 RWD (Highland) | 2024 | $49,950 | not shown | Perth, WA | not shown | [945260771913725](https://www.facebook.com/marketplace/item/945260771913725/) | Trim "RWD" stated in feed title |
| 13 | Perth WA | Model 3 (Highland) | 2024 | $42,500 | not shown | Perth, WA | not shown | [1222053006640532](https://www.facebook.com/marketplace/item/1222053006640532/) | Feed title "hilander" (Highland) |
| 14 | Perth WA | Model 3 (Highland) | 2024 | $46,000 | not shown | Perth, WA | not shown | [1391211312901985](https://www.facebook.com/marketplace/item/1391211312901985/) | Trim not stated |
| 15 | Adelaide SA | Model X P100D (7 seater) | 2016 | $54,990 (was $59,990) | not shown | Adelaide, SA | not shown | [1998200260868166](https://www.facebook.com/marketplace/item/1998200260868166/) | Feed title "p100d (7 seater) 780hp"; price drop shown |
| 16 | Canberra ACT | Model 3 (Highland) | 2024 | $43,500 | not shown | Canberra, ACT | not shown | [1871621640630665](https://www.facebook.com/marketplace/item/1871621640630665/) | Trim not stated |
| 17 | Canberra ACT | Model 3 Long Range AWD | 2023 | $44,999 | not shown | Canberra, ACT | not shown | [1191645987126957](https://www.facebook.com/marketplace/item/1191645987126957/) | Feed title "lr awd" |
| 18 | Canberra ACT | Model 3 Long Range AWD | 2025 | $57,000 | not shown | Canberra, ACT | not shown | [30222149800710672](https://www.facebook.com/marketplace/item/30222149800710672/) | Feed title "longe range awd" (Highland LR) |
| 19 | Hobart TAS | Model 3 Long Range AWD (Dual Motor) | 2022 | $41,250 | not shown | Dodges Ferry, TAS | not shown | [1180375767714983](https://www.facebook.com/marketplace/item/1180375767714983/) | Feed title states awd, long range, dual motor |

Photo URL: **not obtainable** with the text reader (images are stripped; a
direct page fetch was blocked by Facebook with an error page). Item pages
that loaded show "Product photo of …" entries, so photos exist on the item
page itself. Muse/the Space should pull the cover image from the item URL.

## Possible — in-scope year, variant not stated (58)

These need a trim check before they can be kept. All are 2022–23 Model 3
(only LR/Performance are in scope) or 2016+ Model S/X (only 85/100 kWh are
in scope), unless noted. Full list with prices and URLs is in
`raw/feed-captures.md` (marked `P`). Summary by city:

| City | Count | Notable items |
|---|---:|---|
| Sydney | 10 | 2023 Model 3 $37,000 (115,000 km, listed 8 weeks); 2022 Model 3 $36,000 (was $38,000); 2023 Model 3 $32,990; 2023 Model 3 $36,000; 2023 Model 3 $41,500 (was $43,900); 2023 Newcastle $41,000; 2022 Model 3 $36,990; 2019 Model X $54,990; 2016 Model X $45,000; 2016 Model S Central Coast $33,000 |
| Melbourne | 13 | 2022 Model 3 $28,000 (was $30,000, listed 15 weeks); 2022 Model 3 $34,000; 2022 Model 3 $33,500; 2022 Wollert $30,000; 2023 Model 3 $30,000 (was $32,000); 2023 Geelong $33,500; 2023 Model 3 $32,500 (was $34,900); 2023 Model 3 $28,000 (was $31,500); 2017–2019 Model X ×5 ($45,000–$75,000); 2019 Model X $50,000 (was $62,000) |
| Brisbane | 14 | 2022 Model 3 $27,999; 2022 Model 3 $33,000; 2022 Model 3 $32,500 (was $35,000); 2023 Model 3 $36,900; 2023 Model 3 $31,600 (16K km); 2023 Model 3 $30,000 (was $32,500, 177K km); 2024 "Tesla" $40,500 (114K km, model not stated); 2017 Model X $44,000; 2017 Model X Gold Coast $74,990 (was $79,990); 2020 Model X Gold Coast $139,000 (37K km); 2017 Model S $39,000 (was $47,000, 162K km); 2018 Model S $65,000; 2019 Model S $42,800; 2019 Model S Gold Coast $27,990 |
| Perth | 11 | 2022 Model 3 ×5 ($31,999–$45,000); 2023 Model 3 ×5 ($27,500–$38,000); 2019 Model S $95,000 |
| Adelaide | 5 | 2022 Model 3 $34,000; 2023 Model 3 $29,500 (was $31,000); 2023 Model 3 $32,000; 2016 Model S $45,000 (just listed); 2018 Model X $32,500 |
| Canberra | 3 | 2022 Model 3 Gungahlin $30,500; 2022 Model 3 $38,900; 2022 Model 3 "long range" $16,480 — **bait-price caveat**, implausibly low |
| Hobart | 1 | 2020 Model S $49,990 (was $56,990) — 2020 AU Model S should be 100 kWh Long Range/Performance; confirm trim |
| Darwin | 1 | 2023 Model 3 Palmerston NT $40,000 (was $50,000) — variant not stated |

Unverified lead (search-index snippet only, not in the live feed):
item 971121275559050, "2023 Tesla model 3 long range in Palmerston, NT
AU$40,000" — stale snippet; the live Darwin feed shows item 1872243123754438
at the same price. Treat as the same car until checked.

## LDU-gated pre-facelift Model S (2) — hand to task 003

| City | Car | Price | km | Item |
|---|---|---:|---|---|
| Perth | 2014 Model S 85 | $20,000 (was $22,000) | not shown | [1065587502659107](https://www.facebook.com/marketplace/item/1065587502659107/) |
| Brisbane | 2015 Model S | $29,990 | 73K km (feed) | [1361505331575240](https://www.facebook.com/marketplace/item/1361505331575240/) |

Neither shows LDU evidence in the feed; excluded from kept count.

## Noise filtered out (164)

- Model Y (all years) — largest group.
- Out-of-range Model 3 years (2019–2021, 2020 Performance etc.).
- 2022–23 Model 3 confirmed RWD/standard: Perth 2023 RWD $34,990; Brisbane
  2023 standard $27,000; Adelaide 2022 standard range $28,000.
- 90 kWh Model S/X: Canberra 2016 Model S 90D $32,999 (was $37,999).
- Bait / implausible prices: Sydney 2024 Model 3 $550, 2023 $500, 2023 $480,
  2023 $450; Melbourne 2023 $123, 2023 $425, 2026 $450; Brisbane 2022 $4,500,
  2023 $1,000, 2024 Model S "Free"; Perth 2026 Model S $5,000; Adelaide 2024
  Model 3 $420; Canberra 2024 Model Y $250/$480.
- Write-off: Sydney 2025 Model 3 (item 1561948201429247) — item page says
  "statutory write-off that runs"; feed showed $18,000 (was $20,000), item
  page showed A$12,000. Excluded.
- Other makes/models in mixed feeds (Holden, Honda, Kia, BYD, Chery, Porsche,
  Ford, Toyota, etc.).

## Access limits and what was tried

- **Canberra / Hobart / Darwin slugs**: `facebook.com/marketplace/<city>/...`
  fell back to US locations (San Francisco, Centertown MO, Tuscaloosa AL).
  The state-suffixed slugs worked: `canberra-act/tesla`, `hobart-tas/tesla`,
  `darwin-nt/tesla-model-3`.
- **Sydney Model S page**: `sydney/tesla-model-s` returned only
  "See more on Facebook" on two attempts (no listings). Sydney Model S
  coverage is therefore incomplete; the generic `sydney/tesla` feed was read
  instead.
- **Perth Model X page**: returned only the filter boilerplate, truncated
  before any listings on two attempts. Perth Model X coverage is incomplete.
- **Melbourne Model S page**: returned filter boilerplate with zero listings.
- **Item pages**: logged-out item pages loaded intermittently; several
  returned "Web fetch is temporarily unavailable" or a login wall. Where an
  item page loaded, the seller description was truncated ("… See more") and
  km was often absent. No item page was retried more than twice.
- **Photo URLs**: not obtainable via the text reader; direct fetch blocked.
- **Dedupe against the Space's 11 tracked Marketplace listings**: not
  possible from this repo (Space data is not here). Muse to dedupe by item
  URL, price and km. No cross-post matches were asserted.
- **Flagged car** SSE-AD-21073853 is a Carsales listing and is not re-reported
  here.
