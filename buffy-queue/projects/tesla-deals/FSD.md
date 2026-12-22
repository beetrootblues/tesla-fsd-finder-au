# FSD finder merge (23 Dec 2026)

Moe directed merging this repo's FSD-finder logic into the Tesla Deals
Search Space. Source of truth for classification rules: `classify.py` in
repo root (value + confidence + evidence triples; negation guard; HW date
windows AP1/AP2/AP2.5/HW3/HW4; MCU1/MCU2; AU S/X never HW4; outright FSD
transfers, subscription does not; transferable free Supercharging only
pre-~2017 deliveries). `pricing.py` fair-price scoring needs >=3 real
comparables. `dealership_scan.py` registry approach feeds coverage task 005.

Space changes (Muse): FSD/EAP/HW/MCU/Supercharging fields per listing,
FSD filter + badges, seller-question prompts in details, daily refresh
classifies new listings. Buffy task: queue/006.
