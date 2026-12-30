# Task 003 — Pre-facelift Model S LDU-evidence hunt (result)

- Status: in-review (PR opened by Buffy)
- Project: tesla-deals
- Checked: 2026-12-23, 10:40–10:52 AEDT (Melbourne)
- Confidence: **Unverified** — all rows are seller/listing claims; no
  invoice or part number sighted. Muse to verify.
- Raw sources: `raw/sources.md`

## In-scope pre-facelift Model S with explicit LDU evidence (Grade B)

| # | Car | Price (AUD) | km | Location / seller | Evidence grade | LDU evidence (quoted briefly) | Battery | Supercharging claim + transferability | MCU / CCS | Suspension | URL |
|---|---|---:|---:|---|---|---|---|---|---|---|---|
| 1 | 2015 Model S P85D | $35,000 excl. govt charges | 166,000 | Morphett Vale SA, private (AmazingEV) | **B** | "Large Drive unit was recently replaced by tesla (2024)"; "High Voltage Fuse replaced" | 85 kWh original ("Still has the original High Voltage Battery"; 4 mV cell variance / 4 AH CAC variance claimed) | Claims "Free Tesla Supercharging for the life of the car"; transferability **not evidenced** — check Tesla app/invoice | MCU2 Upgrade stated; CCS Charge Upgrade stated | "Lowered links (originals included)"; air suspension not stated | [amazingev.com.au](https://amazingev.com.au/listings/tesla-model-s-p85d-free-lifetime-supercharging) |
| 2 | 2015 Model S P85D | $35,500 excl. govt charges | 80,000 | NSW private (Byron Bay area) | **B** | "new back motor on warranty" (rear drive unit on a P85D; no invoice, date or part number stated) | 85 kWh (HV battery capacity 85.0 kWh; no upgrade claimed) | "Free Charging at Tesla stations"; transferability **not evidenced** (March 2015 build; typical window) | "upgraded both screens in car" (likely MCU2, not explicit); CCS2 socket listed | Smart Air Suspension (listed) | [Carsales SSE-AD-20955456](https://www.carsales.com.au/cars/details/2015-tesla-model-s-p85d-auto-awd/SSE-AD-20955456) |
| 3 | 2015 Model S P85D → P90D Ludicrous (known car, verified live) | Auction: current bid $20,250 (10 bids) | 177,458 | Wyong NSW, private (RR Auctions lot 363) | **B** | "its Large Drive Unit has also previously been replaced by Tesla"; "received a replacement Large Drive Unit from Tesla under warranty" | New 90 kWh battery fitted by Tesla Aug 2026 with Ludicrous upgrade; 4-year Tesla battery warranty from Aug 2026 (seller-reported) | Seller reports lifetime free Supercharging **and connectivity transfer** with the car, "confirmed by the seller with Tesla" — seller-reported only, get it in writing | MCU2 upgrade by Tesla; CCS not stated | Smart Air Suspension (listed) | [rrauctions.com.au/lot/363](https://rrauctions.com.au/lot/363) |

### Caveats

- **#1 AmazingEV**: listing says 2015 P85D, AWD, 85 kWh, Midnight Silver
  Metallic, 21" Turbine wheels, Highway Autopilot (AP1), Premium
  Connectivity. Rego expiry shown as June 2026 (expired). No invoice seen.
  The "replaced by Tesla (2024)" unit could be a Rev U / coolant-delete
  unit, but the listing does not say so — ask for the invoice and part
  number ending.
- **#2 Carsales SSE-AD-20955456**: listing is a 4-seat car ("Executive Rear
  Seats"), bronze/cream, build March 2015, compliance August 2015, rego
  expiry March 2027, RWC provided. Carsales option pack lists "Ludicrous
  Speed Upgrade" while HV battery is listed as 85.0 kWh — **per BRIEF this
  is a red flag** ("Ludicrous needs the 90 kWh upgrade"). Treat the
  Ludicrous claim as unverified until Tesla documentation is sighted. The
  "new back motor on warranty" is the evidence; no date or part number is
  given.
- **#3 RR Auctions lot 363**: live auction, closes Wednesday 30 December at
  5:40 AM; 10 bids, current $20,250 (auto-bid increments), buyer's premium
  7% + GST (min AU$1,650 inc GST). VIN 5YJSB7H49FF092237; Red Multi-Coat /
  Tan; 19" Turbine wheels; dual onboard chargers; PPSR/NEVDIS clear per
  listing. Auction platform notes descriptions are supplied by the seller.
  Already on the known list — status verified, not re-reported as new.

## Known cars — status check (not re-reported as new)

| Known car | Status on 2026-12-23 | Notes |
|---|---|---|
| Flagged 2015 P85D, Carsales SSE-AD-21073853, $33,900, 166,856 km, QLD | **Still listed** | Carsales list pages mostly show $33,900, but one price-sorted page shows $29,900 and another shows $30,990 — likely a recent price drop with mixed caches. Muse: confirm live price. Evidence unchanged (rear drive units replaced Aug 2022, coolant delete upgraded, 90 kWh battery 18 May 2021, lifetime free unlimited Supercharging, Intel MCU / HW3, CCS). Grade B. |
| 2016 Melbourne Marketplace P85D Ludicrous, $40,000 / 267,000 km | **NOT FOUND** | Not in the Melbourne Marketplace feeds read today (model-3, model-s, model-x) and no public search hit. The generic `melbourne/tesla` feed was not read and the item URL is not in the queue — needs a direct re-check. Not re-reported. |
| RR Auctions lot 363 P85D→P90D Ludicrous | **Live auction** | See #3 above; 10 bids, $20,250, closes 30 Dec 2026 5:40 AM. |

## Excluded — no LDU evidence sighted (11)

Per the hard filter these are excluded and not listed as rows. Examples:
- [Carsales SSE-AD-21239713](https://www.carsales.com.au/cars/details/2015-tesla-model-s-p85d-auto-awd/SSE-AD-21239713) — 2015 P85D, $38,880, 51,102 km, VIC private, just listed; seller description not retrievable, so no evidence either way.
- [Carsales SSE-AD-5222003](https://www.carsales.com.au/cars/details/2015-tesla-model-s-p85d-auto-awd/SSE-AD-5222003) — 2015 P85D, NSW private, 187,000 km (another page shows 179,000 km and $59,999); no LDU evidence.

Others counted: Carsales SSE-AD-20690403 (2015 P85D, $45,000,
200,000 km); SSE-AD-18208200 (2014 P85, $50,000, 53,828 km, ACT);
SSE-AD-16212752 (2015 Model S 85, $46,999, 89,000 km, VIC);
SSE-AD-21160289 (2015 Model S 60, $30,300, 67,000 km, VIC);
SSE-AD-21148723 (2015 Model S 70, price not captured);
SSE-AD-20671899 (2014 Model S 85, 64,149 km, Carlton NSW — states free
Supercharging is not transferable, no LDU evidence);
CARBIDS lot 1673377 (11/2014 Model S 85 RWD, 130,250 km, NSW — "runs and
drives well", no log book, no LDU evidence);
Marketplace 1065587502659107 (2014 Model S 85, $20,000, Perth — from task
001 sweep, no LDU evidence shown);
Marketplace 1361505331575240 (2015 Model S, $29,990, 73K km, Brisbane — from
task 001 sweep, no LDU evidence shown).

Out of scope for this task and not counted: pre-facelift 85D/70D
(SSE-AD-21115667, SSE-AD-21211071, SSE-AD-19454044 — not in the BRIEF's
independent list) and facelift 60 kWh (Autotrader 2017 Model S 60,
$32,950, 120,993 km — facelift section is 85/100 kWh only).

## Sources searched

Carsales public listing pages and list pages (via web search index and
`read_url`), Drive/Autotrader/CarsGuide (web search), CARBIDS, RR Auctions,
AmazingEV, Gumtree/eBay/Marketplace (web search), plus the task 001
Marketplace captures. Carsales blocks direct automated access (DataDome):
the SSE-AD-20955456 page loaded once via `read_url`; SSE-AD-21239713 failed
and was not retried more than once.

Context found (not listings): Jaunt Motors (Melbourne) advertises an LDU
coolant delete at $5,499 and says a full replacement motor is about
$15,000; a Tesla Motors Club Australia thread notes repaired LDUs since
2023 have the coolant-delete modification (part suffix "U"). A Jaunt or
Tesla invoice naming the part number would lift a Grade B car to Grade A.
