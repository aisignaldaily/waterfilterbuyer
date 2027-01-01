# Pain gaps: Water Filter Buyer

Researched 2026-12-11 from public owner discussions and reviews. Not published (build.py does not copy research/).

**Method and limits.** Reddit could not be reached from this run (no reddit.com results came back and direct fetches were blocked), so nothing below is from Reddit. A later run should re-check r/WaterTreatment, r/Plumbing and r/HomeImprovement in a browser and adjust. Evidence comes from:
- retailer reviews (Home Depot, Lowe's)
- Trustpilot and Reviews.io
- owner forums (Metafilter, Houzz, FineHomebuilding, FiltersFast forum, Woot, iRV2, Hacker News, PhysicsForums, Reef2Reef)
- pro reviews (Consumer Reports, Bob Vila, House Digest, WaterFilterGuru)
- NSF and EPA

Brand and seller blogs are used only to show that a question is common, not as neutral evidence. Counts are what we saw ourselves, not population estimates. Everything is summarized in our own words.

---

## 1. Leaks and flooding (push-fit fittings, housings, tanks, faucets)
Owners report slow or sudden leaks under the sink from quick-connect fittings, O-rings, housings and air-gap faucets. Leak detectors and auto shut-off valves are usually sold separately. Slow seepage that nobody notices does the most damage and may not be covered by home insurance.
- Evidence: 4 owner sources; 5+ brands or retailers publish leak-fix guides.
  - Lowe's APEC RO-PERM reviews: 2 of about 14 report leaks, one with floor damage. https://www.lowes.com/reviews/APEC-Water-High-Efficiency-Permeate-Pumped-Reverse-Osmosis-Drinking-Water-System-ULTIMATE-RO-PERM/1002824114?offset=20
  - Trustpilot, Waterdrop X12 Pro: leak within weeks. https://uk.trustpilot.com/review/waterdropfilter.com/product/waterdrop-x12-pro-undersink-ro-system-with-3-years-extended-warranty-6a06826d3ee01cd5a7cb260a
  - FiltersFast forum: an inlet-only shut-off still lets the tank drain, and a badly cut tube can damage the O-ring. https://forums.filtersfast.com/forums/forum/water-filter-systems/reverse-osmosis/3934-leak-detection-and-shut-off
  - Reef2Reef thread on leaking push fittings. https://www.reef2reef.com/threads/ro-unit-push-fittings-leaking.632940/post-6289060
  - Insurer on slow leaks vs sudden damage. https://westernfinancialgroup.ca/How-Reverse-Osmosis-Systems-Relate-to-Insurance-Coverage
  - Leak protection sold as add-ons: iSpring ALS1 https://www.ispringfilter.com/ispring-als1-leak-detector-and-shut-off-valve-for-reverse-osmosis-and-under-sink-water-filtration-systems---14-quick-connect and FreshWaterSystems LDSV https://freshwatersystems.com/products/ldsv-leak-protector-and-shut-off-valve
- Why underserved: reviews test right after install and do not say whether leak protection is included.
- What we do:
  - Guide: "How to stop a reverse osmosis system from leaking (and which ones include leak protection)".
  - Tool filter: leak protection included.
  - Database fields: `leak_protection`, `fitting_type`, `tank_volume_gal`.

## 2. RO waste water: ratios with no stated direction
Buyers see "2:1" or "3:1" and cannot tell whether it is pure:drain or drain:pure. The figure comes from the maker's test conditions, and low pressure, cold water or high TDS make it worse at home. Consumer Reports gives 3 to 5 gallons of waste per gallon as typical for RO. Some makers publish only an NSF "efficiency" or "recovery" percentage. Countertop units send reject water to a tank you empty by hand.
- Evidence: 6 sources, 5 brands.
  - Consumer Reports buying guide. https://www.consumerreports.org/home-garden/water-filters/buying-guide/
  - Frizzlife on why the ratio misleads. https://www.frizzlife.com/blogs/guide/ro-wastewater-ratio-why-it-misleads
  - iSpring RO500 "2:1 pure-to-drain" at Home Depot. https://www.homedepot.com/p/reviews/ISPRING-Tankless-Reverse-Osmosis-Water-Filtration-System-500-GPD-Brushed-Nickel-Faucet-2-1-Pure-to-Drain-Ratio-RO500/312673873/4
  - Bob Vila on the Waterdrop X16 (3:1). https://www.bobvila.com/reviews/waterdrop-x16-review/
  - iRV2 owners on the AquaTru reject tank. https://www.irv2.com/posts/23942739/
  - Crystal Quest "real drain ratio". https://crystalquest.com/blogs/reverse-osmosis/reverse-osmosis-waste-water
- Why underserved: tables copy the maker's ratio without its direction, the test pressure, or the gallons a household actually drains each month.
- What we do:
  - Guide: "How much water does reverse osmosis waste?"
  - Cost calculator: gallons drained per month and their cost on the water bill.
  - Database fields: `pure_to_drain` (always written pure:drain), `drain_per_gallon`, `efficiency_note`.

## 3. Filter replacement cost creep and proprietary cartridges
Years of brand-only cartridges can cost far more than the system itself, and extras such as remineralizers add to it. Consumer Reports gives replacement prices per cartridge, not per year.
- Evidence: 5 sources, 4+ product types.
  - CR buying guide. https://www.consumerreports.org/home-garden/water-filters/buying-guide/
  - CR on cheaper fridge filters. https://www.consumerreports.org/refrigerators/how-to-find-cheaper-replacement-water-filter-for-your-refrigerator-a1006507992
  - Woot thread: about 5 posts on filter cost, one about $170/yr for a $125 unit. https://forums.woot.com/t/brondell-3-stage-water-filtration-system/97415?page=2
  - iRV2 on AquaTru filter packs plus remineralizer. https://www.irv2.com/posts/23942739/
  - Slickdeals generic fridge filters. https://slickdeals.net/f/16232662-amazon-basics-replacement-refrigerator-water-filter-ge-mwf-advanced-5-40-more
- Why underserved: hands-on reviews skip replacement prices entirely.
- What we do:
  - Guide: "Water filter replacement cost per year" / "cheapest to own, 5-year cost".
  - Cost calculator.
  - Database fields: `filter_cost_per_year` with the math in `filter_cost_note`, `proprietary_filters`.

## 4. "Certified" vs "tested to NSF standards"
Listings say "tested to NSF/ANSI 53" or show a lab report the maker paid for, which reads like certification. Real certification is a public listing for the exact model from an accredited body, with factory audits. Buyers rarely check the listing. This run also found:
- some makers host certificate PDFs on their own CDN
- some list standards that do not appear on any certifier directory
- one NSF listing (iSpring RCC7AK) covers far fewer claims for the base model than for its color variants
- Evidence: 6 sources.
  - NSF on certified vs tested. https://www.nsf.org/blog/consumer/nsf-certified-vs-tested-to-nsf-standards
  - TapWaterData. https://www.tapwaterdata.com/blog/filters/independently-tested-vs-certified-water-filters
  - Consumer Reports on hyped claims, naming NSF, WQA and IAPMO. https://www.consumerreports.org/home-garden/water-filters/buying-guide/
  - Clearly Filtered. https://clearlyfiltered.com/pages/testing-vs-certification
  - Epic. https://www.epicwaterfilters.com/pages/nsf-certified-vs-tested-to-nsf-what-the-difference-actually-means
  - SoftPro. https://www.softprowatersystems.com/pages/certified-vs-tested-to-nsf-standards-marketing-trick-to-spot
- Why underserved: tables say "NSF certified" with no standard, no certifier and no listing link, and mix lab claims in with certified ones.
- What we do:
  - Guide: "Is your water filter actually NSF certified? How to check the listing".
  - Certification checker tool.
  - Database fields: `certifications[]` (standard, body, covers, listing_url, verified), with `maker_tested_claims` kept separate.

## 5. PFAS: certified vs claimed
The kinds of claim buyers see:
- certified PFOA/PFOS reduction under NSF/ANSI 53 or 58
- the newer Total PFAS claim
- the legacy P473 protocol
- maker lab results

EPA says certifications do not yet show reduction to its 2024 PFAS limits, and NSF says updates are in progress.
- Evidence (4 primary sources):
  - EPA. https://epa.gov/water-research/identifying-drinking-water-filters-certified-reduce-pfas
  - NSF timeline. https://www.nsf.org/knowledge-library/forever-chemicals-advancement-filtration-standards
  - NSF on PFOA/PFOS claims. https://www.nsf.org/news/pfoa-pfos-reduction-claims-requirements-added-to-nsf-standards
  - Consumer Reports. https://www.consumerreports.org/water-contamination/how-to-get-pfas-out-of-your-drinking-water-a7303943293
- Why underserved: PFAS is shown as a yes/no column.
- What we do:
  - Guide: "Best water filter for PFAS (certified vs maker-tested)".
  - Tool filter: PFAS claim type.
  - Copy rule: never "removes PFAS"; say what it is certified to reduce.

## 6. Fluoride confusion
People ask whether a pitcher or fridge filter removes fluoride; usually it does not. RO, activated alumina, bone char and distillation can reduce it, and NSF/ANSI 58 has a fluoride claim that only some RO listings carry.
- Evidence (4 sources plus seller pages):
  - PhysicsForums. https://www.physicsforums.com/threads/do-water-filters-remove-fluoride.593812/
  - TapWaterData: 178 of 547 NSF 58 listings carry the fluoride claim in its snapshot. https://www.tapwaterdata.com/fluoride/do-filters-remove-fluoride
  - Woot thread. https://forums.woot.com/t/brondell-3-stage-water-filtration-system/97415?page=2
  - Epic. https://www.epicwaterfilters.com/blogs/quick-drips/do-brita-filters-remove-fluoride
- What we do:
  - Guide: "Do water filters remove fluoride?"
  - Tool filter: certified fluoride reduction.
  - Copy rule: no health position on fluoride; report certification facts only and point readers to their CCR.

## 7. Salt-free "softeners" that do not soften
TAC/NAC conditioners and electronic descalers leave the hardness minerals in the water. Owners report spots and scale continuing, and some switch to salt.
- Evidence: 5 sources, about 4 brands.
  - Home Depot reviews of the Aquasana salt-free unit: about 8 to 10 of 30 report spots or scale. https://www.homedepot.com/p/reviews/Aquasana-600-000-Gal-Whole-House-Salt-Free-Water-Conditioner-with-Pre-Filter-and-Install-Kit-THD-AST-WH/205477443/2
  - US Water Systems comments. https://uswatersystems.com/blogs/blog/switched-from-easy-water-to-a-salt-system?page=2
  - WaterFilterGuru FutureSoft review. https://waterfilterguru.com/springwell-futuresoft-salt-free-water-softener-review/
  - Metafilter. https://ask.metafilter.com/318205/Water-softening-vs-filtration
  - US Water Systems explainer. https://uswatersystems.com/blogs/blog/you-still-cant-soften-water-without-salt
- Why underserved: "best water softener" lists rank conditioners next to ion-exchange softeners.
- What we do:
  - Guides: "Do salt-free water softeners work?" and "water softener vs water filter".
  - Database fields: category softener vs salt-free-conditioner, `uses_salt`.

## 8. Softener sizing, salt use and settings
Owners with a water test still cannot pick a grain capacity or valve type, or work out how iron changes the sizing.
- Evidence:
  - FineHomebuilding. https://finehomebuilding.com/forum/what-size-water-softener-to-get
  - Houzz. https://www.houzz.com/discussions/2881273/help-with-smelly-well-water
  - US Water Systems comments (above)
  - Lowe's sizing chart. https://www.lowes.com/n/buying-guide/water-softener-sizing-chart
  - Angi. https://www.angi.com/articles/what-size-water-softener-do-i-need.htm
- What we do:
  - Guide: "What size water softener do I need?"
  - Possible later tool: softener sizing.
  - Database fields: `capacity`, salt and water per regeneration (from the maker).

## 9. Well water: iron, sulfur, bacteria, sediment and the order to treat them
Owners buy equipment piece by piece and end up with clogged filters or smells that come back. The recurring advice:
- test first
- deal with bacteria at the source, with the health department
- sediment filtration before carbon and softeners
- oxidation for iron and sulfur
- Evidence: 5 owner threads.
  - https://ask.metafilter.com/358914/Can-I-please-get-advice-on-how-to-solve-my-well-water-issues
  - https://ask.metafilter.com/318205/Water-softening-vs-filtration
  - https://www.houzz.com/discussions/2881273/help-with-smelly-well-water
  - https://finehomebuilding.com/forum/treating-h2o-with-iron-and-sulfur
  - https://www.tractorbynet.com/forums/goto/post?id=3455426 (seen in search results only)
- What we do:
  - Guides: "How to test well water" and "best whole house water filter for well water".
  - Finder tool: well path.
  - Copy rule: always a certified lab test; for bacteria, the health department, not a filter alone.

## 10. RO taste: flat, plastic, rubbery
Owners find RO water bland and pay for remineralizers. A plastic or sulfur taste after a filter change is often traced to the tank or post-filter.
- Evidence:
  - House Digest X12 Pro review. https://www.housedigest.com/1982178/waterdrop-x12-pro-reverse-osmosis-filter-review
  - iRV2. https://www.irv2.com/posts/23942739/
  - FiltersFast forum. https://forums.filtersfast.com/forums/forum/water-filter-systems/reverse-osmosis/4017-ro-smell-and-taste-problem
  - Hacker News. https://news.ycombinator.com/item?id=16040985
  - Viomi. https://water.viomi.com/blogs/hydration-lab/plastic-taste-in-ro-water-causes-fixes
- What we do:
  - Guides on RO taste fixes and on whether a remineralization filter is worth it (taste and cost only, no health claims).
  - Database field: `remineralization`.

## 11. TDS meters misused as a safety test
TDS tracks dissolved minerals. It says nothing about lead, PFAS or bacteria, and carbon filters barely change it, so owners wrongly decide those filters "don't work".
- Evidence (7+ sources):
  - Reviews.io, Waterdrop: about 6 of about 12 critical reviews are about TDS. https://www.reviews.io/company-reviews/store/www.waterdropfilter.com-wq1w452/4p
  - House Digest
  - Epic. https://www.epicwaterfilters.com/pages/what-does-tds-in-water-mean-why-a-tds-meter-will-not-tell-you-if-it-is-safe
  - LARQ. https://basq.livelarq.com/wellness/dont-use-tds-meters-to-measure-water-quality/
  - Berkey. https://support.berkeywater.com/about-tds-meters/
  - Aquasana. https://www.aquasana.com/info/tds-meter-what-is-it-and-do-you-need-it-pd.html
  - Culligan. https://shop.culligan.com/pages/about-tds
- What we do:
  - Guides: "Does a TDS meter tell you if water is safe?" and "how to test your water before buying".
  - Copy rule: TDS only as a check on RO membrane health.

## 12. Installation: drilling, drain, air gap, power, code, renters
Under-sink RO often needs:
- a countertop or sink hole
- a drain saddle
- an air gap
- for tankless units, an outlet under the sink

Saddle valves do not meet code everywhere. Renters need setups with no drilling. Softeners and backwashing filters need a drain and power.
- Evidence:
  - Plumbing & Mechanical. https://www.pmmag.com/articles/89964-2006-clean-water-report-p-residential-water-treatment-products-and-installation-issues
  - House Digest
  - Consumer Reports
  - iRV2
  - ESP Water. https://www.espwaterproducts.com/airgap-vs-non-airgap-faucet
  - FreshWaterSystems. https://freshwatersystems.com/blogs/blog/air-gap-leak
  - Aquasana renter guide. https://www.aquasana.com/info/water-filter-for-apartment-pd.html
- What we do:
  - Guides: "Best water filter for renters" and "best reverse osmosis system for renters".
  - Finder renter filter.
  - Database fields: `needs_drilling`, `needs_drain`, `needs_power`.

## 13. Flow and pressure
Whole-house filters and conditioners can lower water pressure (one owner's tankless water heater would not fire). Tank RO fills a glass slowly, and tankless RO adds a pump.
- Evidence:
  - US Water Systems comments
  - Aquasana flow explainer. https://www.aquasana.com/info/decrease-in-flow-rate-after-installing-a-water-filter-pd.html
  - Consumer Reports
  - Reviews.io Waterdrop
  - Bob Vila X16
- What we do:
  - Guides: "tankless vs tank reverse osmosis" and "will a whole house filter lower water pressure".
  - Database fields: `flow_gpd` / `flow_gpm`, `tank`.

## 14. Pitchers: lids, leaks and filters that die early (added 2026-12-15)
Owners report lids that fall off while pouring, leaks, carbon specks and filters that last weeks, not months. Filter life is set by TDS for ion-exchange pitchers, which the box barely mentions.
- Evidence: 4 pages, 3 brands.
  - Trustpilot, ZeroWater: about 9 of 20 visible reviews on short filter life, 5 on leaks, 4 on taste. https://ca.trustpilot.com/review/zerowater.com
  - Best Buy, ZeroWater: 3 of 10 on bad taste. https://www.bestbuy.com/site/reviews/zerowater-6-cup-water-filtration-pitcher-blue/9246064?page=7
  - ConsumerAffairs, Brita: lids, leaks, black specks (about a dozen or more each). https://www.consumeraffairs.com/homeowners/brita_water_filters.html?page=3
  - Clearly Filtered's own reviews: some recent leak reports. https://www.clearlyfiltered.com/collections/filtered-pitcher
- What we do: filter life by TDS table; cost at a fixed gallon a day.

## 15. Shower filters: sold for hard water, certified only for chlorine (added 2026-12-15)
Buyers expect softer water and notice no change; cartridge cost and subscriptions surprise them; pressure falls when a cartridge clogs. NSF/ANSI 177 covers free chlorine only (50% minimum, no chloramine in the test water).
- Evidence: 3 brands.
  - Thingtesting, Jolie: about 7 of 40 no clear change, 5 on filter cost or canceling. https://thingtesting.com/brands/jolie/reviews?p=2 and ?p=11
  - Home Depot, Brita in-line: pressure cut by half, cracked threads. https://www.homedepot.com/p/reviews/Brita-In-Line-Shower-Filtration-System-Chrome-WFSHS102/204644603/1
  - Lowe's, Sprite Slim-Line: drips and cracked housings. https://www.lowes.com/reviews/Sprite-Slim-Line-Chlorgon-2-5-GPM-Shower-Head-Filter/1000224913?offset=160
- What we do: certified vs tested column, showers per cartridge, cost for two people, "won't soften" stated up front.

## 16. Over-set softeners: salt and water bills nobody can explain (added 2026-12-16)
Owners don't know what normal salt or water use looks like, so a softener left on a timer, a too-high hardness setting or a short recharge interval wastes salt for years. Makers publish salt and water per regeneration but never a yearly figure.
- Evidence: 4 threads or makers' help pages, several unnamed older brands.
  - Yesterday's Tractors: 75 lb a month in an older unit vs about 20 lb for two people on a metered valve; one owner's mother went from a bag a month to two bags a year after switching to metered. https://forums.yesterdaystractors.com/threads/salt-useage-softener.1403116/
  - Bob Is The Oil Guy: new homeowner, $100 water bill, softener regenerating every other morning. https://bobistheoilguy.com/forums/threads/water-softener-making-my-water-bill-very-high.338182/
  - NewAgTalk: 50 lb a month from an old Culligan, far less after a metered replacement. https://talk.newagtalk.com/forums/thread-view.asp?tid=355333&DisplayType=flat
  - Whirlpool and Morton both run "excess salt" / "recharging too often" help pages.
- What we do: "water softener cost per year" guide; salt-use sanity check (people x gpg, 45 to 90% of that in lb a month); salt + water cost columns in the softener calculator.

## 17. TDS creep: the first glass after the RO sits (added 2026-12-17)
Owners of tankless units see a high first reading and wait 30 to 60 seconds before filling a glass. Sellers present it as a tankless-only fault, but a reviewer measured it on tank systems too.
- Evidence: 3 owner posts (Waterdrop, Brio, general), 2 measured reviews, 3 brands.
  - Slickdeals, Waterdrop D6: spike to 80-120 ppm, then about 10; waits 30 s to 1 min. https://slickdeals.net/f/16547566-waterdrop-d6-reverse-osmosis-system-600-gpd-tankless-ro-water-filter-system-2-1-pure-to-drain-299
  - Slickdeals, Brio: about 120 ppm first cup, about 60 after. https://slickdeals.net/f/17158177-brio-reverse-osmosis-water-filtration-system-700-gpd-2-1-pure-to-drain-tank-less-under-sink-faucet-mount-138-73
  - Slickdeals, Waterdrop G2 thread: one poster prefers tanks for this reason. https://slickdeals.net/f/15031396-waterdrop-ro-reverse-osmosis-system-g2-600-gpd-2-1-310-clip-50-coupon-310
  - Water Filter Guru, after 10 h idle: G3P800 (tankless) 67 then 34 ppm; iSpring RCC7AK (tank) 114 then 44 ppm.
- What we do: first-pour vs settled table; auto-flush interval as a column when the manual gives it.

## 18. RO tanks lose air or fail; tankless electronics die (added 2026-12-17, weaker)
- TUG forum: two tank owners with bladder or air-pressure trouble, one with 30 trouble-free years. https://tugbbs.com/forums/threads/reverse-osmosis-water-systems-under-counter.377158/
- Lowe's G3P600: 1 of 16 visible reviews dead within 12 hours; JustAnswer G3 shutting off at 1-2 months.
- What we do: warranty length as a column; never state a failure rate.

## 19. Whole-house cartridges: leaking housings, filters that clog early, GPM on the box (added 2026-12-18)
Owners report housings that drip at threads and O-rings, and cartridges that clog weeks into a "6 to 12 month" life. The advertised GPM is usually well above the flow a filter was certified at.
- Evidence: 3 brands plus owner forums.
  - Home Depot, iSpring WGB21B: 7 of 30 visible reviews mention leaks, 3 filter life (one cartridge lasted 12 days). https://www.homedepot.com/p/reviews/ISPRING-2-Stage-Whole-House-Water-Filtration-System-with-4-5-in-x-10-in-Sediment-and-Carbon-Block-Filters-WGB21B/306185026/1
  - Home Depot, Express Water WH300SCKS: 2 of 30 leaks, 1 clogged in 60 days. https://homedepot.com/p/reviews/Express-Water-3-Stage-Whole-House-Water-Filtration-System-Sediment-KDF-Carbon-includes-Pressure-Gauges-and-more-WH300SCKS/308246491/2
  - AnandTech: 10-inch cartridge sold as 6 months lasted about 1. https://forums.anandtech.com/threads/does-this-seem-right-to-you-guys-water-filter-question.2599247
  - Advertised vs NSF-certified flow: 3M AP903 20 vs 10 GPM, Whirlpool WHELJ1 9.6 vs 6.
- What we do: certified vs advertised flow column; replacements counted by gallons (82 gal per person a day), not the calendar.

## 20. Countertop RO: small tanks, constant refilling, reject water to dump (added 2026-12-19)
Owners say the feed tank or pitcher is too small for a family and needs filling several times a day, and the reject water has to be emptied each time.
- Evidence: 3 brands.
  - Waterdrop K19 on Trustpilot: about 5 of 20 visible reviews. https://ca.trustpilot.com/review/waterdropfilter.com/product/countertop-reverse-osmosis-water-filter-system-waterdrop-k19-69faa050412ac45fdb21cd21
  - Dreo on Walmart: 3 of 10 visible reviews. https://www.walmart.com/reviews/product/19703502775
  - Nu Aqua: several reviews on the maker's page mention the small tank. https://nuaquasystems.com/products/nu-aqua-countertop-reverse-osmosis-system
- What we do: ounces you drink and dump per tank, fills per day for two gallons, tank weight and the height needed to lift it out.

## 21. Iron filters that stop working: cartridges overwhelmed, air injection that can't keep up (added 2026-12-20)
Well owners report iron stains or the sulfur smell returning weeks after install, from cartridge systems and from air-injection and peroxide systems alike. Usually the filter was sized to the average reading, or the well changed (drought, wet season).
- Evidence: 4 brands/systems plus owner forums.
  - Home Depot, Home Master HMF3SDGFEC: 5 of 30 visible reviews (filters replaced after a month, smell back in a month, leaks). https://www.homedepot.com/p/reviews/Home-Master-Whole-House-Three-Stage-Fine-Sediment-Iron-and-Carbon-Water-Filtration-System-HMF3SdgFeC/203515354/4
  - Home Depot, iSpring WCFM500K: reviews of iron not removed, lingering smell, a unit that would not backflush. https://homedepot.com/p/ISPRING-Iron-Manganese-and-Hydrogen-Sulfide-Water-Filtration-System-Whole-House-Set-and-Forget-Last-up-to-10-Years-WCFM500K/316668042
  - Home Depot, Aquasana Rhino Well UV: owner says it doesn't remove iron (it isn't rated for it). https://www.homedepot.com/p/reviews/1Aquasana-Rhino-Whole-House-Well-Water-Filter-System-Carbon-and-KDF-Filtration-with-UV-Purifier-Filters-Sediment-WH-WELL-CT-UV/326570288/1
  - TractorByNet: 20-inch cartridge black in 3-4 weeks instead of 3-6 months. https://www.tractorbynet.com/forums/goto/post?id=3455426
  - AnandTech 2022: sulfur breakthrough in drought on peroxide/air injection. https://forums.anandtech.com/threads/well-water-sulfide-question.2605648
- What we do: maker limits side by side, "buy for the worst reading, leave headroom", backwash pump-flow column, gallons of backwash per year.

## 22. Dealer softener quotes: $2,000 to $10,000 for the same ion exchange (added 2026-12-22)
In-home demos and "free water tests" lead to softener quotes several times the price of NSF-listed box-store units, with deadlines and financing. Owners can't tell what the extra money buys.
- Evidence: 3 sources, 4 brands (Culligan, EcoWater, Kinetico, RainSoft), 14+ owners.
  - Houzz: installed softener-only quotes $2,053 Culligan, $2,449 EcoWater, $2,796 Kinetico; no vendor mentioned bypassing hose bibs. https://www.houzz.com/discussions/2526941/water-softener-kinetico-vs-ecowater-vs-culligan-and-other
  - Straight Dope: RainSoft in-home demo $7,000, dropped to $2,500 with an end-of-week deadline. https://boards.straightdope.com/t/rainsoft-water-conditoners-softners/417083
  - ConsumerAffairs RainSoft page 4: about 12 price complaints ($6,000, $9,000+, a $10,000 plan), one on financing interest. https://www.consumeraffairs.com/homeowners/rainsoft.html?page=4
  - Penn State Extension warns against sellers' free tests and claims. https://extension.psu.edu/water-softening
  - ConsumerAffairs Kinetico page 3 (2024-2025): $8,000 and $14,000 systems, $450 technician visit, $500 filter change, covered repair still billed a service call, dealer no-shows. https://www.consumeraffairs.com/homeowners/kinetico.html?page=3
  - TapWaterData owner-quote medians (2024-2026): Kinetico $5,500 (n=11), Culligan $5,750 (n=10), EcoWater $6,700 (n=9), RainSoft $9,250 (n=8). https://www.tapwaterdata.com/water-softener-cost/brands
  - Note 2026-12-31: the Houzz threads are 17-19 years old; prefer the TapWaterData medians for current prices. Used in /guides/culligan-vs-kinetico-water-softener/.
- Why underserved: "do I need a water softener" pages are written by sellers or send readers to "free estimate" forms.
- What we do: H2 in "do I need a water softener"; possible guide "Culligan vs box-store softener" or "is RainSoft worth it" if Search Console shows dealer-name impressions; ask for the exact model's NSF/ANSI 44 listing.

## 23. Certified only under a condition the buyer may not meet (added 2026-12-26)
A certification holds at the tested capacity, pressure or water type, but the maker's own instructions or indicator let buyers go past it. Owners don't see the gap; reviewers don't mention it.
- Evidence: 2 brands, maker documents.
  - Culligan ZeroWater: IAPMO certificate W-17155 rates ZEROF filters at 20 gal (2 gal/day) for lead, PFAS, fluoride and nitrate, while Culligan's filter-life chart says 40+ gal in water under 50 ppm TDS and tells buyers to swap at a meter reading of 6. https://shop.culligan.com/cdn/shop/files/W-17155_06-26-2026_Certificate.pdf and https://shop.culligan.com/pages/culligan-with-zerowater-technology-support
  - Aquasana HealthShield RO: manual limits the nitrate claim to 60 psig or more and the arsenic claim to chlorinated water (noted 2026-12-23 weekly review).
  - Owner side (filter life varies wildly with TDS): Lowe's Culligan filter, about 6 of 18 short-life reports. https://www.lowes.com/reviews/Culligan-With-ZeroWater-Technology-Pitcher-1-Months-Replacement-Filter/5016744563
- What we do: state the certified capacity and conditions next to the claim; cost math uses the certified schedule; flag when an indicator can run past it.

## Weaker signals
- **Countertop RO in hard water:** early filter clogging (refilling is now #20). https://ca.trustpilot.com/review/aquatru.com?page=2
- **Warranty and customer service:** refused claims and dealer visit fees.
- **Filter-life indicators:** one report only.

## Table columns to add
- Certification: standard, body and listing link, plus whether we saw the listing ourselves
- Maker-tested claims, labelled "the maker says"
- PFAS claim type
- Fluoride claim
- Pure:drain ratio, always written pure:drain, with gallons drained per gallon
- Filter cost per year with the schedule assumed
- 5-year cost to own
- Flow (GPD for RO, GPM for whole-house)
- Tank or tankless
- Needs drilling, drain or power
- Air gap
- Leak protection
- Reduces hardness (y/n)
- Grain capacity
- Well suitability (iron ppm, H2S)
- Remineralization
- Warranty

## Topics this suggests (ranked; each still needs the autocomplete check)
1. Is your water filter actually NSF certified? How to check the listing
2. Best water filter for PFAS (certified vs maker-tested)
3. Do salt-free water softeners work? / water softener vs water filter
4. How much water does reverse osmosis waste?
5. Best whole house water filter for well water (test first, then this order)
6. Water filter replacement cost per year (5-year cost compared)
7. What size water softener do I need?
8. Do water filters remove fluoride?
9. Best reverse osmosis system for renters / best water filter for renters
10. How to stop an RO system leaking
11. Tankless vs tank reverse osmosis
12. Does a TDS meter tell you if water is safe?
13. Why does my RO water taste weird?
14. Will a whole house water filter lower water pressure?
15. Do I need an air gap for reverse osmosis?

## Data notes from building the product database (2026-12-11)
- Few certifications could be confirmed on a live certifier directory from this run: NSF listings for iSpring RCC7AK, Waterdrop Chubby pitcher and Brita Elite (OB06). WQA and IAPMO directories did not return results to automated searches. Next run: open pld.iapmo.org and wqa.org listings in a browser for AquaTru (IAPMO files W-10188/10193/10194/10195), Waterdrop G3 (IAPMO WC-13976), Aquasana (WQA), Epic, ZeroWater and PUR (IAPMO).
- SpringWell prices load by script and were not readable, so they are null in the database. Fill them from a browser.
- None of the whole-house filters or softeners in the database showed a contaminant-reduction certification. Their certifications cover materials or structure only. This is itself a guide angle.
