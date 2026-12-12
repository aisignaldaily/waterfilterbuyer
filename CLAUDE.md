# Water Filter Buyer (waterfilterbuyer.com)

Affiliate review site: reverse osmosis systems, under-sink, countertop and pitcher filters, whole-house filters, water softeners and conditioners, and water testing. Owner: Raheel. All site email (hello@waterfilterbuyer.com), notifications and questions go to raheelsohail@gmail.com. Timezone America/Chicago. Sister sites: stillwaterandsteam.com, teeroomjournal.com, lawnandpoolrobots.com, homepowerandair.com, laserengraverbuyer.com, waterfilterbuyer.com (do not cross-link heavily).

## How the site works
- Static site. Edit sources, run `python3 build.py`, commit BOTH sources and `public/`, push to `main`.
- Cloudflare Pages serves `public/` (no build command). Pushing to `main` deploys in ~1 minute.
- `src/pages/*.html`: page bodies with front matter (title, description). `{{guides:<hub>}}`, `{{guides:all}}`, `{{latest:N}}` insert guide cards.
- `src/guides/<slug>.md`: articles. Front matter: title, description, hub (reverse-osmosis|under-sink|whole-house|softeners|water-testing), type (Buying guide|Comparison|How-to|Deals|Review), date, updated (YYYY-MM-DD), minutes, optional `draft: true`.
- `data/products.json`: the product database (brand, model, price, specs, official URL, source URLs, date checked). Guide tables and the tools use these numbers. Update a product's entry when you re-check it.
- `static/`: style.css, favicon, robots.txt, `_redirects` (affiliate short links `/go/<name>`). `ga_id.txt` holds the Google Analytics ID.
- `social/<slug>.md`: social kit per guide (not published). `research/`: not published.
- Commit as "Water Filter Buyer" <aisignaldaily.news@gmail.com>; push with `git -c push.negotiate=true push origin HEAD:main`.

## Content rules (non-negotiable)
- Author byline is Raheel (real person). Never invent personas, testimonials, reviews, or claim hands-on testing that did not happen. Say "researched from specs, prices and owner feedback" unless Raheel tried it.
- Every price, spec and warranty is checked against its source on the day of writing; link sources.
- Affiliate links only through `/go/<name>` redirects once a program approves us; otherwise link to the brand or retailer page without tracking.
- Disclosure near the top of every page (template handles it). Discount codes only if provided by the brand or network. Never offer cashback or rebates from our commission.
- Never bid on brand names in paid ads.
- Guides are published on a schedule and not read by a person first; the How we review page says so. Keep it true.

## Site-specific rules (health-adjacent: strict)
- No health or medical claims. Never say a filter makes water "safe", "pure" or "removes all". Say only what a product is certified to reduce, naming the NSF/ANSI standard (42, 53, 58, 401, 44, 55, 61, 372, P473 legacy/PFAS under 53/58) and linking the certification listing (NSF, WQA, IAPMO, CSA).
- Claims backed only by the maker's own or third-party lab reports are labelled "the maker says" or "tested by [lab] per the maker", never presented as certification.
- Tell readers to start from their utility's annual Consumer Confidence Report (CCR) or a certified lab test, especially for private wells.
- Installation notes: plumbing, drain and air-gap needs for RO, drain and power for softeners, local plumbing codes, and filter-change schedules.
- Pain-gap columns where relevant: waste-water ratio (drain:pure), filter cost per year, flow rate (GPD or GPM), tank or tankless.

## Affiliate programs (apply at 8-10 guides)
Aquasana (10%+, 30-day), US Water Systems (10%, 45-day), Waterdrop (6.4-10%), WaterAnywhere (6-8% + recurring filters), SpringWell (4%, 14-day), AquaTru, iSpring, Express Water, APEC (check terms on each program page). Amazon only as backup.

## SEO / AEO checklist for every guide
Searcher-wording title and H2s (from Google/Bing autocomplete); answer-first sentence under the title and every H2; one ORIGINAL cross-brand table (8-12 products, each row sourced, drawn from data/products.json); "Good for / Skip it if"; true cost-to-own math with assumptions shown; FAQ in searcher wording (bold questions or H3s under an "FAQ" H2); 3-5 internal links including the matching tool; visible updated date; sources. Never pad or duplicate; drop a weak topic.

## Pain gaps
Before choosing a topic, read research/pain-gaps.md (when present). Prefer its topics and add its table columns where they apply.

## Launch plan
Launch target: 30 guides, a product database and the tools. The daily task writes two guides per run until 10 guides are live, then one per run until 30 and after; refresh the oldest guide (30+ days) on Tuesdays and Saturdays. Email raheelsohail@gmail.com only if something fails.

## Topic value check (Raheel's standing rule, added 2026-12-11)
Before writing ANY guide, pick the topic with the most search value, not just the next one on a list:
1. Pull Google and Bing autocomplete for 3-5 seeds around the candidate topics (affiliate-keyword-research skill: open the suggest URLs in the browser, or WebFetch them).
2. Prefer topics that appear on BOTH engines, show buying intent ("best", "vs", "worth it", "for [use]", "under $X"), and that a small site can win (specific, long-tail) over broad head terms.
3. Check that the topic is not already covered on the site (no duplicates; refresh instead).
4. Use the exact searcher wording in the title, H2s and FAQ questions, and answer each in the first sentence (for AI answers: Google AI Overviews, Bing Copilot, ChatGPT).
5. Record the chosen phrasing and the runner-up topics at the end of research/pain-gaps.md or research/topic-log.md so later runs skip them or pick them up.

## Season calendar (added 2026-12-11; our planning estimates, confirm with Google Trends when in doubt)
Steady all year. Spring (Mar-May): well-water testing and whole-house topics. Summer: PFAS news cycles and city water quality reports (CCRs arrive by July 1). New Year: RO and under-sink upgrades.
When two candidate topics score about the same in the Topic value check, pick the one whose season is now or starts within 8 weeks (Google needs weeks to rank a new page).

## Build features (added 2026-12-11; keep them working)
build.py imports extras.py: social card images per guide (static/og/, committed; regenerated when a title changes), "Keep reading" related guides, real sitemap lastmod dates, /feed.xml, /llms.txt, WebSite/Organization/ProfilePage schema. Commit static/og/ with each new guide. Do not remove these.

## Money checklist for every guide (added 2026-12-11)
- Lead with the buying-intent answer, then the comparison table; every product row links the maker or retailer page (or /go/ once approved) so a click is one step away.
- Add a "Price check" line with the date and the cheapest place we found (maker or retailer), never invented discounts.
- Link the matching tool and 1-2 related guides (keeps readers on the site, which matters for ads later).
- Prefer topics with commissionable products (online sellers with affiliate programs listed above) over dealer-only products.
- One ORIGINAL visual per guide, drawn in code from the guide's own sourced numbers (inline SVG in the markdown, or a PNG made with Pillow saved under static/img/<slug>-*.png): e.g. run-time or cost-over-5-years bars, a sizing diagram, a room/clearance diagram. Give it alt text and a one-line caption with the source. Never copy brand photos unless a program supplies them for affiliates.
- Topic clusters: each hub gets one pillar guide plus narrow guides that link up to it; link new narrow guides to the pillar and the pillar back to them.

## Every-guide gate (added 2026-12-12; must pass before publishing or refreshing)
Why: Google's 2026 core updates hit affiliate sites hardest. The losers were templated "best X" roundups and spec-scraped pages that add nothing the maker couldn't write. Winners had original data, useful tools and front-loaded answers. AI answer engines cite pages that answer in the first ~100 words, are fresh, and are mentioned elsewhere. If a guide can't pass this gate, skip the topic.
1. Pain gap (required): use at least one relevant pain gap from research/pain-gaps.md as a table column, an H2 section or the guide's angle (e.g. fan noise, subscription cost, warranty fine print, fumes, waste water). Summarize the owner-complaint pattern in our own words with the evidence links. Never call it our testing. If no pain gap fits, note why in research/topic-log.md. If you find a new recurring complaint (3+ owners, 2+ brands), add it to pain-gaps.md.
2. Information gain (required): before writing, read the top 3-5 results for the exact query (WebSearch/WebFetch) and list in topic-log.md what they lack. The guide must add at least two of the following:
   - an original cross-brand table with a column the top results don't have;
   - cost-to-own math with assumptions shown;
   - a "what each brand says" table where sources disagree;
   - the owner-complaint pattern;
   - a worked example or calculator link;
   - a clearly labelled "What we couldn't verify" line.
   No spec dumps; no "best X under $Y" list without its own data.
3. Answer first (AEO): the first 100 words answer the exact search question with a specific number or recommendation and who it fits. Every H2 is a searcher question answered in its first sentence. FAQ uses searcher wording (FAQPage schema comes from the build). Numbers carry units and a linked source.
4. Freshness: visible updated date; refreshes re-check every price, spec and link; add a one-line "What changed" note.
5. Honesty: "researched from specs, prices and owner feedback". No invented testing, reviews, quotes or results. Maker claims are labelled as claims.
6. After publishing, the guide is reachable from its hub page and from 1-2 related guides, and the social kit includes one helpful forum-style answer with no link.
