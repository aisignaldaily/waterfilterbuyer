# Topic log: Water Filter Buyer

Record of topics chosen (with the exact searcher wording used) and runner-ups, so later runs skip or pick them up.

## 2026-12-11 (run 1): no guide; setup steps took both slots
- Step A: pain-gap research saved to research/pain-gaps.md (13 gaps).
- Step B: product database built (data/products.json, 31 products across RO, countertop RO, under-sink, countertop, pitchers, whole-house, softeners and salt-free conditioners), plus tool 1 of 3: /water-filter-finder/.
- Next run: tool 2 (/water-filter-cost-calculator/) takes one slot, so write ONE guide (site still under 10 guides).
- Candidate guide topics to run through Google and Bing autocomplete next (pain-gap angles first):
  1. best water filter for PFAS (certified vs maker-tested): database has certified PFAS claims for AquaTru Carafe/Classic, Aquasana SmartFlow RO, Claryum, Clean Water Machine, ZeroWater (maker-stated certifications; listings still to open)
  2. how much water does reverse osmosis waste (database has pure:drain or efficiency for 9 RO models)
  3. water softener vs water filter / do salt-free water softeners work
  4. best reverse osmosis system for renters
  5. NSF 42 vs 53 vs 58 explained / how to check if a filter is NSF certified
  6. water filter replacement cost per year
- Open data tasks before writing tables: open IAPMO (pld.iapmo.org) and WQA listings in a browser for AquaTru, Waterdrop G3, Aquasana, Epic, ZeroWater and PUR and set certifications[].verified/listing_url; read SpringWell prices in a browser (they load by script).

## 2026-12-11 (run 2, extra run): tool 2 + one guide
- Tool 2 built: /water-filter-cost-calculator/ (purchase + install + filters over N years, cost per gallon, RO drain water and its cost, comparison by type). Next tool: /water-filter-certification-checker/.
- Autocomplete (Google + Bing, 2026-12-11):
  - "how much water does reverse osmosis" -> Google: waste, use, how much waste water does reverse osmosis produce, cost; Bing: waste, use, how much water is wasted in reverse osmosis, reverse osmosis waste water ratio
  - "reverse osmosis waste" -> both: waste water, waste water ratio; Google: waste water uses, waste water for plants; Bing: waste water reuse
  - "best water filter for pfas" -> both: removal, microplastics and pfas; Google: and lead, and fluoride, under sink; Bing: pitcher, whole house
  - "water softener vs" -> both: water conditioner, whole house filter, reverse osmosis, filter, descaler
- CHOSEN: "How much water does reverse osmosis waste?" (on both engines verbatim; long-tail; matches pain gap #2 and the new cost calculator). Published /guides/how-much-water-does-reverse-osmosis-waste/. H2s/FAQ use "waste water ratio", "use for plants", "tankless", "countertop", "WaterSense".
- Runner-ups (pick next):
  1. "best water filter for pfas and microplastics" / "best water filter for pfas under sink" (both engines, buying intent). First open IAPMO and WQA listings so certification rows can link the certifier's listing.
  2. "water softener vs water conditioner" (both engines; pain gap #7)
  3. "water softener vs whole house filter" (both engines)
  4. "best reverse osmosis system for renters"
- Note: Google/Bing suggest URLs and Semrush (no API units) were blocked at first this run; a retry of WebFetch worked.

## 2026-12-11 (run 3, live session at Raheel's request): tool 3
- Tool 3 built: /water-filter-certification-checker/ (standard per contaminant, certified models with status "listing checked" or "maker states", and a separate "claimed, but not certified" list from the new products.json field claims_only). All three tools now exist; tools.html no longer says "coming", so daily runs go straight to guides.
- RO waste guide updated to the new money checklist: original SVG chart (drain gallons per year), a "Price check" line, and a link to the checker.
- Still open: IAPMO (pld.iapmo.org) and WQA directories are script-driven and did not load through WebFetch; NSF has no AquaTru listing (it is IAPMO-certified per the maker). Verify in a browser when one is available.
