# Task 006 — FSD-claim sweep (results)

- Task: `buffy-queue/queue/006-fsd-finder-merge.md`
- Branch: `buffy/006-fsd-sweep`
- Checked: 2026-12-23, 10:55–12:10 AEDT (Melbourne)
- Sources: Carsales public pages, Drive, drivesales.com.au, AmazingEV, RR Auctions. Facebook Marketplace item pages were login-walled; treated as NOT FOUND for this sweep.
- Evidence: `buffy-queue/results/006/raw/sources.md` (URL + checked time + quoted seller text per row).
- Confidence: every value is a **seller claim** unless marked otherwise. None verified against a VIN/vehicle settings screen. Defaults to Unverified per queue rules.

## Scope applied

In-scope variants only (per `projects/tesla-deals/BRIEF.md`): 2022–23 Model 3 LR/Performance; 2024+ Highland Model 3 (RWD/LR/Performance); Model S 85/100 kWh (facelift) and pre-facelift P85D/P85/P85+/RWD 60/70/85 with LDU evidence; Model X 100D/P100D/100 kWh. Excluded variants (RWD 2022–23, 60/70/75/90 kWh S/X, 75D/90D X, no-LDU pre-facelift S) are counted, not listed. Negated mentions counted separately.

## Results table

Confidence key: confirmed = seller explicitly states it in text; likely = strong but indirect; possible = ambiguous or subscription-only. All are claims.

| # | Variant | Year | Price (AUD, excl. govt unless noted) | km | Location | Source | FSD / EAP claim (quoted briefly) | HW claim | Confidence | Red flags |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Model 3 RWD (Highland) | 2024 | $58,100 | 28,000 | VIC private | [SSE-AD-20247355](https://www.carsales.com.au/cars/details/2024-tesla-model-3-rear-wheel-drive-auto/SSE-AD-20247355) | "Comes with lifetme full self drive. Valued at $10100." Option pack: "Full Self Driving Capability (Lifetime option N/A as of 1/4/2026)" | not stated (HW4 likely) | confirmed | Outright FSD (pre-1/4/2026 cutoff) — transfers on private sale. Verify option pack on invoice. |
| 2 | Model 3 LR AWD (Highland) | 2024 | $41,200 | 73,000 | QLD private | [SSE-AD-20699007](https://www.carsales.com.au/cars/details/2024-tesla-model-3-long-range-auto-awd/SSE-AD-20699007) | "Full Self-Driving (Supervised) capability" | HW4 (AI4) seller | possible | Wovi passed due to minor damage; price low for LR; unclear outright vs subscription. |
| 3 | Model 3 LR AWD (Highland) | 2024 | $49,990 | 54,239 | QLD dealer (Yatala) | [OAG-AD-26543221](https://www.carsales.com.au/cars/details/2024-tesla-model-3-long-range-auto-awd/OAG-AD-26543221) | "Full Self-Driving (Supervised) Currently active via subscription" | HW4 (AI4) dealer | confirmed | Subscription — does NOT transfer. |
| 4 | Model 3 RWD (Highland) | 2024 | not recovered (sold) | 49,269 | VIC dealer | [OAG-AD-26222169](https://www.carsales.com.au/cars/details/2024-tesla-model-3-rear-wheel-drive-auto/OAG-AD-26222169) | "ENHANCED AUTOPILOT ($5,000) PURCHASED OUTRIGHT, STAYS WITH THE CAR FOR LIFE"; "FSD V14 WORKS TODAY, AT HALF THE MONTHLY PRICE" | HW4 dealer | confirmed | EAP outright (transfers) + FSD via subscription at half price. Sold/unavailable. |
| 5 | Model 3 RWD (Highland) | 2024 | $43,500 | 57,988 | QLD private | [SSE-AD-21198435](https://www.carsales.com.au/cars/details/x/SSE-AD-21198435) | "HW4, so it can run the full and latest versions of FSD" | HW4 seller | confirmed | HW capability claim only; no FSD ownership claim. |
| 6 | Model 3 RWD (Highland) | 2024 | $45,971 | 33,714 | WA dealer | [OAG-AD-26518832](https://www.carsales.com.au/cars/details/2024-tesla-model-3-rear-wheel-drive-auto/OAG-AD-26518832/) | "Full Self Driving Computer hardware 4" | HW4 dealer | confirmed | HW capability claim only. |
| 7 | Model 3 Performance (Highland) | 2024 | $66,950 | 54,240 | VIC dealer | [OAG-AD-26489228](https://www.carsales.com.au/cars/details/2024-tesla-model-3-performance-auto-awd/OAG-AD-26489228) | "FSD COMPUTER HARDWARE 4. FSD V14 OPERATES TODAY"; "AUTOPILOT" | HW4 dealer | confirmed | FSD via subscription (dealer). |
| 8 | Model 3 LR AWD (Highland) | 2024 | not recovered (sold) | 59,300 | VIC dealer | [OAG-AD-26195833](https://www.carsales.com.au/cars/details/2024-tesla-model-3-long-range-auto-awd/OAG-AD-26195833/) | "Full FSD V14 works on this car today via subscription" | HW4 dealer | confirmed | Subscription; sold/unavailable. |
| 9 | Model 3 RWD (Highland) | 2024 | not recovered (sold) | not stated | QLD dealer | [OAG-AD-26329710](https://www.carsales.com.au/cars/details/2024-tesla-model-3-rear-wheel-drive-auto/OAG-AD-26329710) | "HW4 Full Self-Driving Computer ... Full Self-Driving Capable Available via Tesla subscription" | HW4 dealer | confirmed | Subscription. |
| 10 | Model 3 RWD (Highland) | 2024 | not recovered (sold) | not stated | VIC dealer | [OAG-AD-26301124](https://www.carsales.com.au/cars/details/2024-tesla-model-3-rear-wheel-drive-auto/OAG-AD-26301124) | "HW4 Computer, Full-Self Drive (Supervised) capable" | HW4 dealer | confirmed | Capable (subscription). |
| 11 | Model 3 LR AWD (Highland) | 2024 | not recovered | 39,600 | private | [SSE-AD-20914671](https://www.carsales.com.au/cars/details/2024-tesla-model-3-long-range-auto-awd/SSE-AD-20914671) | "Full autonomous driving available with subscription" | not stated | confirmed | Subscription. |
| 12 | Model 3 Performance (Highland) | 2024 | $75,990 | 17,806 | dealer (drivesales) | [drivesales.com.au](https://drivesales.com.au/listings/2024-tesla-model-3-performance-35021) | "FSD Computer Hardware 4 from the factory running full FSD V14 today" | HW4 dealer | confirmed | FSD via subscription (implied). |
| 13 | Model 3 LR AWD (Highland) | 2024 | not recovered (sold) | ~28,500 | VIC private | [SSE-AD-20333084](https://www.carsales.com.au/cars/details/2024-tesla-model-3-long-range-auto-awd/SSE-AD-20333084) | Option pack: "Full Self Driving Capability (Monthly subscription from 1/4/2026)" | not stated | confirmed | Subscription. |
| 14 | Model 3 LR AWD (Highland) | 2024 | not recovered | not stated | private | [SSE-AD-20919285](https://www.carsales.com.au/cars/details/2024-tesla-model-3-long-range-auto-awd/SSE-AD-20919285) | "Comes with HWD 4 FSD subscription compatible" | HW4 seller | confirmed | Subscription compatible. |
| 15 | Model 3 LR AWD | 2023 | not recovered | 37,018 | QLD private | [SSE-AD-20359566](https://www.carsales.com.au/cars/details/2023-tesla-model-3-long-range-auto-awd/SSE-AD-20359566) | Option pack: "Enhanced Autopilot"; "Full Self Driving Capability (Monthly subscription from 1/4/2026)" | not stated (HW3 likely) | confirmed | EAP + FSD subscription. |
| 16 | Model 3 LR AWD | 2023 | $51,500 | 55,136 | NSW private | [SSE-AD-18734393](https://www.carsales.com.au/cars/details/2023-tesla-model-3-long-range-auto-awd/SSE-AD-18734393) | "Tesla Enhanced Auto Pilot ... FSD would cost $75 per month instead of the usual $149" | not stated | confirmed | EAP purchased; FSD at discounted sub rate. |
| 17 | Model 3 LR AWD | 2023 | $37,500 | 75,000 | VIC private | [SSE-AD-20265738](https://www.carsales.com.au/cars/details/2023-tesla-model-3-long-range-auto-awd/SSE-AD-20265738) | Option pack: "Enhanced Autopilot" | not stated | confirmed | EAP. |
| 18 | Model S P100D | 2018 | $58,500 (cache: $69,000) | ~108,000–110,200 | NSW private | [SSE-AD-20698176](https://www.carsales.com.au/cars/details/tesla-model-s-2018/sse-ad-20698176/) | "Full Self-Driving (Supervised) - paid for up front"; "Upgraded to Hardware 3.0" | HW3 (upgraded) | confirmed | FSD outright (transfers). Free Supercharging explicitly NOT transferable. |
| 19 | Model S P100D | 2018 | $57,990–$59,990 | 102,100 | VIC dealer | [OAG-AD-26017431](https://www.carsales.com.au/cars/details/2018-tesla-model-s-p100d-auto-awd/OAG-AD-26017431) | "SELF-DRIVE INCLUDED"; "FSD COMPUTER HARDWARE 3"; "FSD V14 LITE NOW ROLLING OUT" | HW3 dealer | confirmed | FSD via subscription $149/mo. |
| 20 | Model S P100D | 2018 | $110,000–$115,000 | 13,000 | NSW private | [SSE-AD-20220905](https://www.carsales.com.au/cars/details/2018-tesla-model-s-p100d-auto-awd/SSE-AD-20220905) | "FSD Software" | not stated | possible | FSD claim unclear (outright vs sub). Low km, high price. |
| 21 | Model S P85D | 2015 | $35,500 | 80,000 | NSW private | [SSE-AD-20955456](https://www.carsales.com.au/cars/details/2015-tesla-model-s-p85d-auto-awd/SSE-AD-20955456) | "Ludicrous mode"; "Autopilot"; "Free Charging at Tesla stations" | not stated (AP1 era) | confirmed | RED FLAG: P85D Ludicrous claimed on 85 kWh battery (Ludicrous needs 90 kWh). LDU Grade B. |
| 22 | Model S P85D | 2015 | $33,900 (cache: $29,900/$30,990) | 166,856 | QLD private | [SSE-AD-21073853](https://www.carsales.com.au/cars/details/2015-tesla-model-s-p85d-auto-awd/SSE-AD-21073853) | "Lifetime free unlimited Supercharging"; "Insane and Insane+ driving modes"; "Intel MCU / Hardware 3 upgrade" | HW3 (upgraded) | confirmed | Flagged car (already tracked). Verify Supercharging transferability. |
| 23 | Model S 85 (RWD) | 2015 | not recovered | 155,000 | ACT private | [SSE-AD-19519557](https://www.carsales.com.au/cars/details/2015-tesla-model-s-85-auto/SSE-AD-19519557) | "FREE LIFETIME SUPERCHARGING"; "Auto pilot V1" | AP1 (Mobileye) | confirmed | LDU Grade B (rear drive unit replaced). Free Supercharging likely transferable (pre-2017). |
| 24 | Model S P85D | 2015 | $35,000 | 166,000 | SA (Morphett Vale) | [AmazingEV](https://amazingev.com.au/listings/tesla-model-s-p85d-free-lifetime-supercharging) | "Free Tesla Supercharging for the life of the car"; "Highway Autopilot" | not stated (MCU2 upgraded) | confirmed | LDU Grade B (LDU replaced by Tesla 2024). Verify Supercharging transferability. |
| 25 | Model S P85D→P90D Ludicrous | 2015 | $20,250 (10 bids, closes 30 Dec) | 177,458 | NSW (Wyong, auction) | [RR Auctions](https://rrauctions.com.au/lot/294) | "transferable lifetime free Supercharging"; "Autopilot" | not stated | confirmed | LDU Grade B (LDU replaced by Tesla); 90 kWh upgrade Aug 2026. Auction closes Wed 30 Dec 5:40 AM. |
| 26 | Model X P100D | 2018 | $80,000 | 106,000 | NSW private | [SSE-AD-13405840](https://www.carsales.com.au/cars/details/2018-tesla-model-x-p100d-auto-awd/SSE-AD-13405840) | "Full Self-Driving (FSD) enabled – originally an additional $10,100 option" | not stated | confirmed | FSD outright (transfers). |
| 27 | Model X P100D (variant unverified: 75D + 100 kWh retrofit) | 2016 | $56,500 | 183,000 | NSW private | [SSE-AD-15215352](https://www.carsales.com.au/cars/details/2016-tesla-model-x-p100d-auto-awd/SSE-AD-15215352) | "Lifetime free FSD"; "Lifetime free charging"; "Lifetime free connectivity" | upgraded MCU | possible | RED FLAG: variant unverified (75D upgraded to 100 kWh, reads as P100 via software). "Lifetime free FSD" unusual — verify. |
| 28 | Model X 100D | 2017 | $59,800 | 84,300 | QLD private | [SSE-AD-20743298](https://www.carsales.com.au/cars/details/tesla-model-x-2017/sse-ad-20743298/) | Option pack: "Enhanced Autopilot" | not stated | confirmed | EAP. |

## Negated mentions counted (not listed as present)

- SSE-AD-20671899 (2014 Model S 85): "Free super charge isn't transferable" — 1 negated transferability claim.
- No listing in this sweep explicitly stated "no FSD" / "FSD not included" / "FSD not included". Negated FSD mentions: 0.

## Red-flag search: Model S/X claiming HW4 (AU)

Searched "Carsales tesla model S/X hardware 4 AI4 Australia" (2026-12-23). Result: **no Australian-delivered Model S or Model X listing claiming HW4/AI4 found**. Only HW4-claiming Model S in results was a Finnish listing (saka.fi, 2024 Model S Long Range) — not AU. One AU listing (OAG-AD-26118053, 2018 Model S 75D) claims "FSD COMPUTER HARDWARE 3" (HW3, not HW4) and is an excluded variant. Conclusion: HW4-on-S/X red flag = 0 hits in AU sweep.

## Excluded / out-of-scope counts (not listed above)

- 2022–23 Model 3 RWD with EAP: 3 listings (SSE-AD-21026915, SSE-AD-20055664, SSE-AD-21059026) — excluded variant.
- Model S 75 kWh with HW3/FSD claim: 1 listing (OAG-AD-26118053) — excluded variant.
- Model X 75D/90D with claims: 2 listings (SSE-AD-20331179 75D, OAG-AD-21377063 90D) — excluded variants.
- Pre-facelift Model S with free Supercharging but no LDU evidence: 1 listing (SSE-AD-5222003, 2015 P85D) — excluded per LDU rule.
- Facebook Marketplace AU: no in-scope listings with explicit FSD/EAP/HW4/free-Supercharging claims recovered (item pages login-walled). Treated as NOT FOUND.
- Drive/Autotrader: drivesales entry included above; no additional in-scope FSD-claim listings recovered from Autotrader/CarsGuide.

## Limits and caveats

- Carsales direct page fetches were intermittently blocked (DataDome / "Web fetch temporarily unavailable"); prices marked "not recovered" could not be confirmed. Prices shown are as cached in search snippets and may be stale.
- Seller claims are claims, not verified facts. No VIN decode, no vehicle settings-screen check, no seller contact.
- Deduplication across sources (same car listed twice) not performed; potential duplicates not collapsed.
- FB Marketplace not fully swept (login wall). Drive/Autotrader partially swept.

## Checked-time note

All Carsales/Drive/Autotrader/AmazingEV/RR Auctions pages checked 2026-12-23 between 10:55 and 12:10 AEDT. See `raw/sources.md` for per-row checked times and quoted text.