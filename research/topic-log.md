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

## 2026-12-11 (run 4, scheduled daily task): two guides
- Google/Bing suggest endpoints were blocked from this run (WebFetch permission and the shell proxy refused both hosts), so topic choice used the same-day autocomplete recorded in run 2 above:
  - "best water filter for pfas" -> both engines: removal, microplastics and pfas; Google: and lead, and fluoride, under sink; Bing: pitcher, whole house
  - "water softener vs" -> both engines: water conditioner, whole house filter, reverse osmosis, filter, descaler
- CHOSEN 1: "Best water filter for PFAS" (both engines; buying intent; pain gap #5; New Year RO/under-sink season). Published /guides/best-water-filter-for-pfas/. H2s use: under sink, pitcher, pfas and microplastics, pfas and lead / fluoride, whole house, how to check certification.
- CHOSEN 2: "Water softener vs water conditioner" (both engines; pain gap #7; commissionable SpringWell/Aquasana/US Water/iSpring). Published /guides/water-softener-vs-water-conditioner/. H2s also cover "water softener vs whole house water filter" and "water softener vs descaler" (both engines) so those don't need separate guides yet.
- New products added to data/products.json: LARQ Advanced Under Sink (NSF listing verified: Total PFAS under NSF/ANSI 53), Aquasana SimplySoft 40k (NSF/ANSI 44 via IAPMO, maker states), Waterdrop WHR01, iSpring ED2000. PUR PLUS now carries PFAS (Total PFAS under NSF/ANSI 53 on the IAPMO data sheet, PPF951K filter only).
- Finding: NSF's full NSF/ANSI 53 listing (Dec 5, 2026 currency) shows PFAS claims for few consumer brands (LARQ, Samsung and Whirlpool fridge filters, Omnipure, Microfilter, Mavea, Amway eSpring). Most consumer PFAS claims are IAPMO or WQA certifications that still need a browser to verify.
- Runner-ups (pick next): "water softener vs reverse osmosis"; "do I need a water softener"; "best reverse osmosis system for renters"; "water filter replacement cost per year"; "NSF 42 vs 53 vs 58 explained"; "do water filters remove fluoride"; "what size water softener do I need".
- Data to-do: SpringWell prices still unreadable (no system price on the pages); open IAPMO/WQA listings in a browser for Aquasana, AquaTru, PUR, ZeroWater, Epic.

## 2026-12-12 (run 5, scheduled daily task): two guides
- Google/Bing suggest endpoints blocked again (WebFetch permission timed out; shell proxy refused both hosts). Topic choice used the topic list's searcher wording (Raheel's list), the runner-ups from run 4, pain gaps #3 and #12, and live SERP checks. Re-run autocomplete for both phrases in a browser when one is available.
- CHOSEN 1: "Water filter replacement cost per year" (pain gap #3; buying intent; feeds the cost calculator). Published /guides/water-filter-replacement-cost-per-year/ (hub under-sink). H2s: how much per year, cheapest to own over 5 years, why pitcher filters cost so much, whole house replacement cost, owner complaints, how to lower cost.
  - SERP (top results): Angi (whole-house only, "$50-$300/yr", no brands, no math), SoftPro (dozens of near-duplicate fluoride-cost pages), homewyse (install cost), Frizzlife blog. None compares models, none shows cost per gallon or 5-year cost, none notes gallon-limited pitchers.
  - Information gain: 21-system cross-type table with cost per gallon and 5-year cost at 1 gal/day (assumptions shown), owner-complaint pattern, original 5-year stacked bar chart, "What we couldn't verify".
- CHOSEN 2: "Best reverse osmosis system for renters" (pain gap #12 renters/installation + #1 leaks; New Year RO season; commissionable Waterdrop/AquaTru/iSpring/APEC). Published /guides/best-reverse-osmosis-system-for-renters/ (hub reverse-osmosis).
  - SERP: spam-style roundups (ofzenandcomputing, peggyomara, boundbyflame), brand blogs (Frizzlife, Bluevua, Dreo, Crystal Quest), FreshWaterSystems. Gaps: no filter cost per year, certifications without certifier or links, no landlord/deposit checklist with sources, no 2-year (lease) cost.
  - Information gain: 9-system table with drilling/drain/power, pure:drain, certification as named (certifier), filters per year and 2-year cost; leak complaint pattern; landlord checklist; original 2-year cost chart.
- New products: waterdrop-c1s, bluevua-ropot-lite (maker page read as a cached copy), ispring-rcd100 (filter price not found). Re-checked 2026-12-12: Waterdrop M6CG, C1S, G3P600 filter set; Aquasana Claryum filters; Clearly Filtered filter; ZeroWater 4-pack (Target).
- WebFetch note: only URLs returned by WebSearch could be fetched this run (database URLs needed approval that timed out). aquatru.com redirects blocked, so AquaTru prices are from 2026-12-11.
- Runner-ups (pick next): "do I need a water softener"; "tankless vs tank reverse osmosis" (pain gap #13); "NSF 42 vs 53 vs 58 explained"; "best reverse osmosis system for well water"; "how to test well water"; "best under sink water filter"; "water softener vs reverse osmosis"; "best water filter for renters" (non-RO, pain gap #12).

PRIORITY (revenue review 2026-12-13): 1) REFRESH 'Best Water Filter for PFAS' with the EPA May 2026 proposals (rescind 4 PFAS, PFOA/PFOS deadline to 2031 proposed) at the next refresh slot 2) best under sink water filter 3) best reverse osmosis system for well water 4) how to read your water quality report (CCR).

## 2026-12-13 (run 6, scheduled daily task): two guides
- Google/Bing suggest endpoints blocked again (WebFetch permission timed out; shell proxy 403 for both hosts). Topic choice used the revenue review priorities of 2026-12-13 (#2 best under sink water filter, #3 best reverse osmosis system for well water; both on Raheel's topic list in exact searcher wording) plus live SERP checks. Season: New Year RO/under-sink upgrades. Re-run autocomplete for both in a browser when available.
- CHOSEN 1: "Best reverse osmosis system for well water" (pain gaps #9 well water and #13 pressure; commissionable AquaTru/Waterdrop/APEC/iSpring/US Water). Published /guides/best-reverse-osmosis-system-for-well-water/ (hub reverse-osmosis).
  - SERP: Target search page, This Old House, Bob Vila (general RO), Frizzlife blog, Family Handyman (whole-house), and many expired-domain spam roundups (findingdulcinea, clevelandheart, foliumbiosciences, narcosis-the-game, beatcopgame). Gaps: none list each maker's feed-water limits (pressure, hardness, iron); none map well pressure switches (30/50, 40/60) to RO minimum psi; none separate certified nitrate/arsenic from claims; none explain arsenic III vs V for wells; no 5-year cost.
  - Information gain: original feed-limits table from 8 manuals, pressure-range chart vs switch settings, certified vs claimed nitrate/arsenic, 5-year cost table, owner-complaint pattern (low pressure, iron), "What we couldn't verify".
- CHOSEN 2: "Best under sink water filter" (pain gaps #4 certified vs tested, #3 filter cost, #13 flow, #1 leaks; becomes the under-sink hub pillar). Published /guides/best-under-sink-water-filter/ (hub under-sink).
  - SERP: Consumer Reports (paywalled), Bob Vila, This Old House, BestReviews, WaterFilterGuru, Family Handyman, spam roundups. Gaps: certifications shown without certifier or listing, no 5-year cost, budget filters' chlorine-only certification not flagged, retailer claims not checked against listings.
  - Information gain: 11-filter table with "certified to reduce" vs status (listing seen / maker states), 5-year cost chart colored by certification status, owner complaints, mismatches between maker claims and listings.
- New products: aquasana-claryum-direct-connect, waterdrop-15ua, frizzlife-sk99-new, multipure-aquaversa, 3m-aqua-pure-ap-dws1000, ao-smith-ao-us-200, home-master-tmafc-erp, apec-ro-perm. Feed-water limits added as well_note for 7 RO models.
- Runner-ups (pick next): "how to read your water quality report (CCR)" (revenue priority #4); "tankless vs tank reverse osmosis"; "do I need a water softener"; "NSF 42 vs 53 vs 58 explained"; "how to test well water" (links to the new well RO guide); "best whole house water filter for well water"; "Aquasana vs SpringWell".
- Data to-do: open IAPMO (myplc.iapmo.org) and WQA listings in a browser for Claryum Direct Connect, Claryum 3-Stage, AquaTru, Aquasana SmartFlow, Epic, Frizzlife; find 3M AP-DW80/90 and iSpring US31 filter prices; recheck 3M price.

PRIORITY (Bing demand 2026-12-14): what size water softener do I need (grains calculator idea) | salt-free water softener vs salt-based | water softener cost per year (salt, water, power) | best water softener for well water | best shower filter (NSF 177 listings) | best water filter pitcher (NSF 42/53/401 listings).

## 2026-12-14 (run 7, scheduled daily task): two guides
- Google/Bing suggest endpoints blocked again (WebFetch permission timed out for both hosts). Topic choice used the Bing Webmaster demand check of 2026-12-14 ("water softener" 9.8K impressions, the biggest term on the site, with 1 softener guide) and its priority list (#1 what size water softener do I need, #4 best water softener for well water), both in searcher wording, plus pain gaps #8 (softener sizing) and #9 (well water). Re-run autocomplete in a browser when available.
- CHOSEN 1: "What size water softener do I need?" Published /guides/what-size-water-softener-do-i-need/ (hub softeners, How-to).
  - SERP: GE support, Angi, Lowe's, Culligan, Bob Vila, Home Depot, Aquasana, WaterFilterGuru, Waterdrop blog. Gaps: none says the grain number in the name is at the max salt dose (Whirlpool 40,000 = 18,000 at 3.5 lb; Aquasana 40,000 rated 13,269 at 3 lb); gallons per person range 65-90 with no explanation; Lowe's and Aquasana charts are images; no salt or water cost by setting; flow sizing only mentioned.
  - Information gain: weekly-grains table by people x hardness; 9-softener table of capacity at lowest/highest salt dose with NSF listing status; salt-per-year math by setting; original chart (name vs capacity at lowest dose); "What we couldn't verify".
- CHOSEN 2: "Best water softener for well water". Published /guides/best-water-softener-for-well-water/ (hub softeners, Buying guide).
  - SERP: Bob Vila (no prices, no iron limits, 2025), WaterFilterGuru (iron limits for SpringWell only, no listing links), Culligan (no models), spam roundups (findingdulcinea, waterdefense, watertechadvice). Gaps: no per-model iron limit from the maker, no NSF listing links, no well-pump supply-flow check, no salt-dose capacity.
  - Information gain: iron-limit table and chart (12 to 1 ppm), maker vs retailer disagreement (Morton 9 vs 4 ppm), treatment order, bucket test for 3 gpm, 5-year cost math.
- New products: whirlpool-whes40, whirlpool-whes48, morton-m34, ge-gxsh40v (NSF 44 listings verified for all four), aquasana-simplysoft-60k, us-water-fleck-5600sxt. Updated: aquasana-simplysoft-40k (capacity at 3 lb, iron 1 ppm), us-water-matrixx (now $1,466.95), springwell-ss1.
- Runner-ups (pick next): "water softener cost per year" (salt, water, power; data now in products.json); "best shower filter" (NSF/ANSI 177 listings; Bing 2.0K); "best water filter pitcher" (Bing 1.1K; 5 pitchers in DB); "how to read your water quality report (CCR)"; "tankless vs tank reverse osmosis"; "NSF 42 vs 53 vs 58 explained"; "how to test well water".
- Tool idea: softener sizing calculator (people, gpg, iron, salt setting -> grains/week, salt/yr) using the new capacity-by-dose data.

## 2026-12-15 (run 8, scheduled daily task): two guides
- Google/Bing suggest endpoints blocked again (WebFetch permission not answered). Topic choice used the Bing demand check of 2026-12-14 and yesterday's runner-ups: "shower filter" 2.0K (2nd biggest term on the site, no guide) and "water filter pitcher" 1.1K (no guide). Both are cheap-ticket, "best" intent. Re-run autocomplete in a browser when available.
- CHOSEN 1: "Best shower filter". Published /guides/best-shower-filter/ (hub whole-house, renamed "Whole-house and shower filters"; first guide in that hub).
  - SERP: Water Filter Guru (own tests, cost for 5 of 13, only Weddell certification linked), Bob Vila (2023, no certifications or costs), NBC Select ("tested to NSF-177 per brand"), CNN, mindbodygreen, spam roundups. Gaps: none separates certified from tested across brands, none says the standard's pass mark is 50%, none warns that chloramine isn't covered, none explains Jolie's 2024 NSF notice vs its current listing, none shows showers per cartridge.
  - Information gain: 11-filter certified vs tested table, 5-year cost for two people and chart, showers-per-cartridge math, NSF notice timeline, complaint pattern, "What we couldn't verify". Pain gaps #3, #4, #13 and new #15.
- CHOSEN 2: "Best water filter pitcher". Published /guides/best-water-filter-pitcher/ (hub under-sink).
  - SERP: Consumer Reports (paywall), Water Filter Guru (4 picks, own tests), NBC Select (no certifier, no yearly cost), PopSci (2023), inspectandtest (no filter prices). Gaps: no certified vs claimed grid, no ZeroWater life by TDS in dollars, nobody flags that PUR's basic and PLUS filters differ on PFAS or that Brita's Canadian sheet has a PFOA/PFOS claim the US page doesn't.
  - Information gain: certified/claimed/neither grid, 10-pitcher cost at 1 gal/day, TDS cost table, complaint pattern. Pain gaps #3, #4, #6, #11 and new #14.
- Corrected: PFAS guide's Brita Elite row (Canadian PFOA/PFOS certification). Certification checker text on fluoride pitchers and NSF 44 softeners.
- Products: +11 shower filters (new category "shower"), +6 pitchers; re-checked Brita Elite, PUR PLUS, ZeroWater, Clearly Filtered. 69 in total.
- Runner-ups (pick next): "water softener cost per year"; "how to read your water quality report (CCR)"; "tankless vs tank reverse osmosis"; "best whole house water filter for city water" (hub has no whole-house guide yet); "Brita vs PUR" / "ZeroWater vs Brita" (data now in DB); "chlorine vs chloramine in tap water"; "NSF 42 vs 53 vs 58 explained"; "how to test well water".
- Data to-do: open WQA and IAPMO directories in a browser for Sprite, AquaTru Shower, Brita Elite (W-13905), LifeStraw, Amazon Basics.

## 2026-12-16 (weekly revenue review): steering for the daily task
- Google/Bing suggest endpoints blocked again (WebFetch permission not answered for suggestqueries.google.com and api.bing.com), so no fresh autocomplete this week. WebSearch SERP checks were used instead. Re-run autocomplete in a browser when one is available.
- New tool live: /water-softener-size-calculator/ (people x gallons x hardness, iron adjustment, days between regenerations, salt per year by salt setting). Every softener guide should link it. products.json softeners now carry `capacity_by_salt`, `max_iron_ppm`, `max_hardness_gpg`, `capacity_source`; when a new softener publishes capacity by salt dose (Morton M27 and M30 do, in the same Morton manual), add those fields and it appears in the calculator table automatically.
- SERP check, "water softener size calculator": Lowe's, Angi, GE, Bob Vila, Culligan, Aquasana and WaterFilterGuru are articles with no working calculator; Lowe's and Aquasana charts are images. SoftPro has a calculator on a subdomain plus many near-duplicate pages, uses 80 gal/person, 5 gpg per ppm iron and a 1.25 factor, and shows no capacity by salt dose and no salt per year. Our gap filled: salt-dose capacity and salt cost per setting.
- SERP check, "Brita vs PUR" / "ZeroWater vs Brita": Reviewed, Consumer Reports (paywall), WaterFilterGuru, YourBestDigs, tapwaterdata, Culligan's own comparison. Crowded, but none seen leading with certified vs claimed per filter model. Still worth one guide each from the pitcher data.
- PRIORITY for the next runs (New Year RO/under-sink season starts now; softeners are the biggest Bing term):
  1. "water softener cost per year" (salt, water, power): data and the calculator are ready; link the calculator as the worked example.
  2. "tankless vs tank reverse osmosis" (New Year RO upgrades; pain gap #13).
  3. "Brita vs PUR" (certified vs claimed per filter, cost per gallon; pitcher pain gap #14).
  4. "ZeroWater vs Brita" (TDS cost table already in the pitcher guide).
  5. "how to read your water quality report (CCR)" (feeds every tool).
  6. "best whole house water filter for city water" (hub still has only the shower guide).
- REFRESH flag, best-water-filter-for-pfas: a dated EPA rule-status paragraph and FAQ were added Dec 16 (proposals of May 2026 are NOT final; 2024 limits and the April 2029 date still apply). The full refresh is still due: re-check every price and listing, shorten the 79-character title (searcher phrase first), and add the "What changed" line. The `updated` date was left at Dec 11 on purpose because prices were not re-checked.
- Title flag: water-softener-vs-water-conditioner has an 81-character title; shorten at its refresh.
- Possible new product to check (not added): iSpring RSH8PAK tankless RO (press release seen in search results, not opened).

## 2026-12-16 (run 9, scheduled daily task): one guide (11 live before this run, so one per run)
- Google/Bing suggest endpoints blocked again (WebFetch permission not answered). Topic choice used the Dec 16 revenue review priority #1 and the Bing demand check ("water softener" 9.8K, the biggest term on the site). Re-run autocomplete in a browser when available.
- CHOSEN: "Water softener cost per year". Published /guides/water-softener-cost-per-year/ (hub softeners, How-to). Pain gaps #8 (salt use and settings) and new #16 (over-set softeners).
  - SERP: about 15 of the top 20 results are near-duplicate SoftPro (seller) pages that contradict each other ($150-800 vs $75-150 a year; power "under $1" vs $30-100); Clear Water Arizona (seller, Phoenix only, no water rate); TapWaterData (best: sourced rates, but one generic 32k unit, no models); WaterFilterGuru ("under $50", no assumptions); less.co.uk (UK). Gaps: none gives per-model salt AND water from manuals, none separates city from well/septic, none shows that a low salt dose can cost more in water and sewer, none has a salt-use sanity check.
  - Information gain: 9-model table at low and high salt dose, cost by household and hardness, city vs well, break-even water rate, original stacked chart, "what each source says" table, owner pattern, "What we couldn't verify".
- CORRECTED: the WHES40 figures on the site came from a 2004 manual. Whirlpool's 2023 manual says 17,300 at 3.4 lb, 31,600 at 9 lb, 40,000 at 15.5 lb, 7.6 gpm (matches NSF's listing). Fixed in products.json, the sizing guide, the well guide, the calculator and the sizing social kit. GE's salt-dose table was found (Home Depot PDF e483633c); its iron/hardness limits (8 ppm, 110 gpg) are lower than GE's spec sheet (10 ppm, 125 gpg), so both are shown. LESSON: check a manual's revision date and compare its flow with the NSF listing before using it.
- Upgraded /water-softener-size-calculator/: 11 softeners, drain water and salt + water cost, water/sewer rate input.
- Products: +5 (Whirlpool WHES44, Rheem RHS42, Morton M27, M30, WaterBoss 900), 74 in total. New field `water_by_salt` [[salt lb, gallons per regeneration]].
- Runner-ups (pick next): "tankless vs tank reverse osmosis" (New Year RO); "Brita vs PUR"; "ZeroWater vs Brita"; "how to read your water quality report (CCR)"; "best whole house water filter for city water"; "how much salt should a water softener use" (now an H2 here, don't write separately); "potassium chloride vs salt for water softener" (price data ready).
- Data to-do: the $6 per 1,000 gallons water rate in the RO waste guide and the conditioner guide is low against EPA's 2024 average of $18.72 water + sewer; rework both at their refresh (a note was added to the conditioner guide). WaterBoss 5.5 lb water figure (13.9 gal) looks low beside its other rows; confirm with the maker's current manual. The existing WHES48 and M30 have no US price yet.

## 2026-12-17 (run 10, scheduled daily task): one guide (12 live before this run)
- Google/Bing suggest endpoints blocked again (WebFetch permission not answered). Topic choice used the Dec 16 priority list (#1 was published Dec 16, so #2), the New Year RO season, and pain gap #13. WebSearch returned a full page of results on the exact phrase.
- CHOSEN: "Tankless vs tank reverse osmosis". Published /guides/tankless-vs-tank-reverse-osmosis/ (hub reverse-osmosis, Comparison).
  - SERP: Waterdrop, Frizzlife (3+ near-duplicate posts), Crystal Quest, AllFilters, SimPure: all sellers. WaterWorld (2022, guest author) has no figures. Gaps: no five-year cost, no waste cost in dollars, no measured TDS creep for both types, no certification per model, nobody says a full tank pours faster or that "4 gallon" tanks hold about 2.5.
  - Information gain: five-year cost incl. drain water for 7 systems (city and well), chart, first-pour TDS table, efficiency vs recovery explained, 10-system table, owner pattern, "What we couldn't verify". Pain gaps #2, #3, #4, #13, new #17 and #18.
- CORRECTED: Aquasana SmartFlow was listed as tankless in products.json and four guides. Its install manual lists a 2.5 gal storage tank. Fixed in all of them. The iSpring RCC7AK's 12.6% manual efficiency is now in the waste guide's table.
- Products: +3 (Frizzlife PD600-TAM3, iSpring RO500AK-BN, Aquasana HealthShield). Prices refreshed for Waterdrop G3P600/G3P800, Home Master, Express Water, RO-PERM, RCC7AK, ROES-50 (note).
- Runner-ups (pick next): "Brita vs PUR"; "ZeroWater vs Brita"; "best whole house water filter for city water" (hub gap); "how to read your water quality report (CCR)"; "best tankless reverse osmosis system" (data now ready; only if it adds more than this guide); "potassium chloride vs salt for water softener"; "NSF 42 vs 53 vs 58 explained".
- Data to-do: Aquasana's RO page now shows only the HealthShield, so the SmartFlow looks discontinued. At the next refresh of the PFAS, well-water and filter-cost guides, check and swap in the HealthShield (IAPMO, PFOA/PFOS, arsenic V, nitrate, fluoride). Find HealthShield filter prices. New to check: iSpring RSH8PAK ($296.99 seen on iSpring's site) and RO1200AK.

## 2026-12-18 (run 11, scheduled daily task): one guide (13 live before this run)
- Google/Bing suggest endpoints blocked again (WebFetch permission not answered). Topic choice used Raheel's topic list (exact searcher wording), the Dec 16 priority list (#6) and live SERP checks. Picked over "Brita vs PUR" and "ZeroWater vs Brita" because the hub had no whole-house guide, the ticket is 10x higher, and Kind Water (approved on Awin) sells one.
- CHOSEN: "Best whole house water filter for city water". Published /guides/best-whole-house-water-filter-for-city-water/ (hub whole-house, Buying guide; now the hub pillar). Pain gaps #3, #4, #13 and new #19.
  - SERP: Bob Vila (no prices, no certifier per pick), Money (2025, no chloramine or listing links), Water Filter Guru (3 city picks, good prices, says certification unknown), designbeep and digitalnpq/boundbyflame/foliumbiosciences/findingdulcinea (spam roundups; digitalnpq claims six weeks of testing with no data). Gaps: nobody separates certified from tested for chlorine or chloramine, nobody shows certified vs advertised flow, no five-year cost by household size, several still recommend the discontinued Pentair/Pelican PC600.
  - Information gain: 10-filter certified vs claimed table, certified vs advertised flow chart against tap demand, five-year cost for two and four people counted by gallons, what Kind's November WQA Gold Seal does and doesn't cover, owner pattern, "What we couldn't verify".
- Finding: no whole-house (point-of-entry) chloramine claim on NSF's NSF/ANSI 42 list, A through Pentair/RainSoft plus the Solventum and Water Channel Partners (Whirlpool) entries. The page is cut at 500,000 characters, so the rest of P to Z is unread. IAPMO and WQA not searched.
- Products: +5 (A. O. Smith AO-WH-FILTER, 3M AP903, Whirlpool WHELJ1, Kind E-1000, Aquasana Rhino Chloramines), 82 in total. The first three are the first whole-house filters in the database with a verified chlorine listing. Re-checked Rhino (now $799.20), SpringWell CF1 (price filled from Quality Water Lab), iSpring WGB32B, Express Water, Waterdrop.
- Runner-ups (pick next): "Brita vs PUR"; "ZeroWater vs Brita"; "how to read your water quality report (CCR)" (now linked to by the chloramine question); "best whole house water filter for well water" (complete the cluster); "chlorine vs chloramine in tap water"; "potassium chloride vs salt for water softener".
- Data to-do: WHELJ1 price; Kind E-1000 price ($999.98 on its page vs about $770 elsewhere); WQA listing for Kind; the filter-cost guide still shows the Rhino at $999 (Dec 11 price).
- FIXED: guides with a quoted front-matter title (this one and tankless-vs-tank) showed literal quote marks in the H1, page title and social cards. build.py now strips them.

## 2026-12-19 (run 12, scheduled daily task): one guide (14 live before this run)
- Google/Bing suggest endpoints blocked again (WebFetch permission not answered). Topic choice used Raheel's topic list (exact searcher wording), the New Year RO season and live SERP checks. Picked over "Brita vs PUR" and "ZeroWater vs Brita" (cheap ticket, crowded) and over a separate "Waterdrop vs AquaTru" page (answered here in an H2, the cost table and the FAQ; don't write it separately unless Search Console shows demand).
- CHOSEN: "Best countertop reverse osmosis system". Published /guides/best-countertop-reverse-osmosis-system/ (hub reverse-osmosis, Buying guide). Pain gaps #2, #3, #4, #11 and new #20.
  - Overlap check: the renters guide compares countertop with under-sink for a two-year lease. This one is countertop only, five-year cost by gallons, refills and noise. They link to each other.
  - SERP: Water Filter Guru (own measurements, but no five-year cost by gallons, no tank sizes in the roundup), TapWaterData (4 units, says the ROPOT isn't certified to 58), RO Filter Lab (no sources, mixes up models), OwnerSpec (says no brand is on NSF's 58 list), the rest spam roundups (acfc, thirstybear, progressiveradionetwork). Gaps: nobody says which certifications are TDS only across brands, nobody gives fills and dumped ounces per day, nobody shows the Classic beating the Carafe on cost.
  - Information gain: certified-claims table for 11 units, five-year cost at 1 and 2 gallons a day counted by gallon limits, original fill/dump chart, sources-disagree note on Bluevua, owner pattern, "What we couldn't verify".
- Finding: NSF's NSF/ANSI 58 list (current to Dec 15) has Bluevua's ROPOT, ROPOT(UV), Lite, Lite(UV), Travel and Go, each for TDS only. No Waterdrop, Frizzlife, SimPure, APEC or AquaTru (AquaTru and the M6H are IAPMO).
- CORRECTED: the renters guide said Bluevua named no certification for the ROPOT-Lite. It now cites the NSF listing and notes the price is $349 (was $299). `updated` left at Dec 12 because the other prices weren't re-checked.
- Products: +7 (Waterdrop M6H, M6SL, C2SL; Bluevua ROPOT; Frizzlife WB99-C; APEC ROCT-PLUS; SimPure Y7P-BW), 89 in total. Re-checked AquaTru Classic and Carafe, C1S, ROPOT-Lite.
- For the next refresh: the filter-cost, PFAS and renters guides use $129.83 a year for the AquaTru Carafe, which is the calendar schedule. At 1 gallon a day its 300-gallon filters run out sooner (about $138 a year averaged over five years), and at 2 gallons about $240.
- Runner-ups (pick next): "Brita vs PUR"; "ZeroWater vs Brita"; "how to read your water quality report (CCR)"; "best whole house water filter for well water"; "chlorine vs chloramine in tap water"; "potassium chloride vs salt for water softener".
- Data to-do: open IAPMO certificates 18730 (AquaTru 58), 19787 (M6H) and the M6SL report PDF in a browser; SimPure's price after coupon; measured recovery for the AquaTru Classic.
