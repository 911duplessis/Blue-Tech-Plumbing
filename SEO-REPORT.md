# Blue Tech Plumbing (Pty) Ltd: Sample Website Concept & SEO Report

*Concept specification for demonstration only. Not published or represented as an official site. `index.html` is marked `noindex`.*

## 1. Decision summary

**Recommendation (about 75% confidence it outperforms a standard plumber site):** position the business as the **"municipal backup water" specialist** for Fourways, Bryanston and Sandton, not as a generic plumber. Lead with JoJo tank, borehole and pump integration, and use PIRB/COC compliance as the trust layer underneath.

**Why:** the demand is real and recurring, and competitors are weak at it.
- Joburg's Sandton system was reported as the worst-hit by outages in 2026 (Daily Maverick logged 281 throttling/outage incidents in July alone). Bryanston and Illovo pumping stations were reported on bypass in November. People searching "no water" are buying a solution, not a plumber.
- The visible competition is mostly lead-gen networks and thin directory listings with unverified "24/7, arrive in 30 min" claims and no independent reviews. A real local business with real reviews and real content can beat them.

**Second option (lower upside, lower risk):** a conventional "emergency plumber" site. Faster to rank for volume terms but a crowded, low-margin lane. Keep it as the secondary pillar, not the headline.

## 2. What the research did and did not confirm

| Item | Status |
|---|---|
| Business exists at 180 Longleat Ave, Chartwell | **Not independently confirmed** (search found nothing). Taken from the brief and README. |
| PIRB / IOPSA registration | **Unverified.** Check the PIRB public register before using the badge. |
| "5.0★ Customer Rated" | **Unverified.** Use only with a visible review count and Google link. A bare 5.0 with few reviews reads as fake. |
| SANS 10252 / 10254 "certified" | **Wording risk.** Those are standards, not certifications held by a business. Say "installs to SANS 10252/10254". |
| Solar geyser COC under SANS 10254 | **Needs confirming.** One source suggests the PIRB cylinder-scope listing covers electric cylinders and excludes solar ones. Confirm with PIRB what can be certified for solar and word it to match. |
| Borehole rules (City of Joburg) | Consent before drilling (Land Use Scheme 2018 cl. 14(1)), 2023 Water Services By-laws, and a backflow preventer between borehole and municipal supply. Sources are news and law-firm commentary; read the by-law text before publishing detailed claims. |
| Geo-coordinates in schema | **Approximate placeholders** (-25.976, 27.999). Replace with the exact pin from Google Business Profile. |

## 3. Design concept (why it isn't generic)

- **Concept:** a technical drawing sheet. Drafting-paper grid, ink navy, copper-pipe orange and water cyan, with Bricolage Grotesque headlines and JetBrains Mono "spec plate" labels.
- **Hero:** a live animated backup-loop diagram (municipal main → JoJo tank → pump → house, with a swinging pressure gauge) instead of a stock photo of a plumber.
- **Outage Survival Planner:** an interactive calculator (people × litres/day × days → suggested tank size, with a prefilled WhatsApp quote). It is useful, shareable and linkable, and competitors do not have it.
- **Services as "drawing sheets":** each pillar framed around the question the homeowner is asking, not a service menu.
- **Suburb "service line":** the six areas shown as stops on a line, with Chartwell as the home station.
- **Conversion:** WhatsApp-with-photo is the primary CTA (it matches how local jobs get scoped), plus a sticky mobile call/WhatsApp bar. Spec plate lines are visibly labelled "verify before launch".

## 4. Site architecture

```
/                                   Homepage (this concept)
/jojo-tank-borehole-installation/   Pillar 1: backup water
/solar-geyser-installation-coc/     Pillar 2
/leak-detection-burst-pipes/        Pillar 3
/emergency-drain-unblocking/        Pillar 4
/areas/{chartwell,fourways,broadacres,dainfern,bryanston,sandton}/
/guides/borehole-rules-johannesburg/      Evidence-led content
/guides/geyser-coc-insurance/
/guides/how-big-a-jojo-tank/              Hosts the planner
/reviews/   /contact/
```

Each suburb page needs genuinely local content (stand sizes, estate rules, typical issues, named jobs with permission, local reviews). Six near-duplicate pages with swapped suburb names risk being treated as doorway pages.

## 5. Keyword plan (proposed targets; volumes not yet measured)

I did not pull volume data (the SEO tools in this session need account access). **Validate these in Ahrefs/Semrush/GBP Insights before committing.**

| Priority | Page | Primary target | Supporting |
|---|---|---|---|
| 1 | Pillar 1 + guides | `JoJo tank installation Fourways`, `borehole water backup plumber Bryanston` | `borehole to house plumbing Johannesburg`, `JoJo tank and pump installation`, `backflow preventer borehole` |
| 2 | Pillar 2 | `solar geyser COC Sandton`, `plumbing certificate of compliance Fourways` | `geyser compliance certificate insurance`, `PIRB certificate of compliance` |
| 3 | Homepage / areas | `PIRB plumber Fourways`, `plumber Chartwell` | `plumber Dainfern`, `plumber Broadacres` |
| 4 | Pillar 4 | `emergency plumber Bryanston 24/7` | `blocked drain Fourways` |
| 5 | Pillar 3 | `leak detection Fourways` | `water meter running but no leak`, `slab leak detection Johannesburg` |

**Honest expectation:** "emergency plumber" terms are the most competitive and are dominated by the map pack. The realistic early win is the long-tail backup-water and COC queries.

## 6. Technical implementation

- **Schema:** `Plumber` JSON-LD with address, telephone, 24/7 hours, `areaServed` (six suburbs), service catalogue and FAQ is in `index.html`. Add the real `url`, image, GBP `hasMap`/`sameAs`.
- **Do not add `aggregateRating`** for your own business. Google ignores or penalises self-served review markup. Show reviews on-page and let GBP carry them.
- **NAP consistency:** identical name, address and phone across site, GBP and directories.
- **GBP:** primary category "Plumber", add services, service areas and photos. Link the website to GBP. Embed the real map on `/contact/`.
- **Performance:** the concept is a single static file with no images. Keep hero assets as SVG, lazy-load photos, and self-host fonts for launch.
- **Before launch:** remove `noindex`, add `sitemap.xml`, canonical tags and per-page titles/meta.

## 7. Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| Unverified credentials or rating published | Medium | Verify on PIRB and GBP first; label as in the concept |
| Solar COC claim wrong | Medium | Confirm scope with PIRB |
| Thin suburb pages | High if rushed | Local proof and unique content per page |
| Borehole advice out of date (rules are shifting) | Medium | Link to by-law text; date-stamp guides |
| Rankings take months in a map-pack market | High | Pair the site with GBP reviews and local citations |

## 8. Next steps

1. Verify credentials, rating and exact geo-pin with the business.
2. Pull keyword volumes and the competitor SERP in Ahrefs/Semrush.
3. Build the Pillar 1 page and the planner guide first, since they are the differentiator.

## Sources

- Daily Maverick: [Joburg's water woes continue in 2026](https://dailymaverick.co.za/article/joburgs-water-woes-continue-in-2026-with-22-major-outages-in-two-weeks)
- Daily Maverick: [Drilling a borehole in Joburg](https://www.dailymaverick.co.za/article/2025-02-28-thinking-of-drilling-a-borehole-in-joburg-heres-what-you-need-to-know)
- The Citizen: [Borehole use in Gauteng faces legal scrutiny](https://www.citizen.co.za/news/water-is-not-a-free-for-all-borehole-water-use-in-gauteng-faces-legal-scrutiny)
- City of Johannesburg: [About boreholes](https://joburg.org.za/about_/government/Pages/About-Boreholes.aspx)
- City of Johannesburg: [Occupation certificate requirements (plumbing certificate)](https://cpms.joburg.org.za/asset_uplds/docs/Checklists/REQUIREMENTS%20FOR%20AN%20OCCUPATION%20CERTIFICATE%20TO%20BE%20ISSUED%20PART%20X%20AND%20PART%20XA.pdf)
- Competitor/market pages: [North Joburg Plumbing network](https://lp260314-1446-north-joburg-plumbing-hiqekq.pages.dev/), [Plumbers Johannesburg release](https://pressportal.co.za/industry-and-real-estate/story/nvipojdcw7f25xwsbp5d-20251126.html), [Plumber Sandton listing](https://www.bizcommunity.com/Company/PlumberSandton)
