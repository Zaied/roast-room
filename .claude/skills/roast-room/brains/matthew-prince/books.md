# Books: Matthew Prince

Built from the source list and notes on 80 sources. Summaries are in my own words.

Matthew Prince has written no books and names none in these sources; his thinking lives in Cloudflare blog essays, the annual founders' letters, and earnings calls. His major essay series follow, network economics first.

## The bandwidth cost essays
- **The Relative Cost of Bandwidth Around the World (S021, 2014-08-26):** How networks really pay for bandwidth: transit billed at the 95th percentile on capacity, peering at no charge, so effective price is a blend that falls as peering grows. Regional benchmarks show Europe cheapest and Australia dearest because of one carrier's market power. Teaches the stocks-versus-flows cost model, open peering, flat-rate pricing regardless of location, and why attack traffic costs an egress-heavy network nothing.
- **Introducing the Bandwidth Alliance (S020, 2018-09-26):** Egress fees make sense when a cloud carries traffic a long way, not when it hands it to a CDN over a private interconnect in the same building. Teaches charging only where real transit cost exists, and using an open alliance of partners to waive fees for mutual customers.
- **AWS's Egregious Egress (S019, 2021-07-23):** A worked estimate of AWS's markup on egress from wholesale prices, with conservative assumptions and published data. Wholesale transit fell about 23 percent a year while AWS egress barely moved; the only explanation he finds is lock-in. Teaches the egress lock-in test, conservative estimation of a rival's costs, and the rule that older markets carry bigger markups.

## The founders' letters (S001 to S008, 2019 to 2026)
- **A Letter from Matthew Prince and Michelle Zatlyn (S001, 2019-09-13):** The IPO letter and the clearest statement of the business design: free CDN and DNS to land customers, every service on every server, predictable subscription pricing against hardware, efficiency forced by necessity, many small bets, a toehold that moves up market.
- **Annual founders' letters (S002 2020, S003 2021, S004 2022, S005 2023, S006 2024, S007 2025, S008 2026):** Yearly updates on strategy and mission. Key ideas: democratizing what only the largest companies could afford (S002), connectivity cloud versus captivity cloud and inference at the edge (S005), reliability before features after incidents (S006), search engines versus answer engines and paying creators by the buyer's size (S007), and agents as a tragedy of the commons that favors incumbents (S008).

## Product launch essays (giving things away on purpose)
- **Introducing Universal SSL (S022, 2014-09-29):** Free encryption for every customer even though it removed the main upgrade reason. Teaches checking what scale can bear before giving a feature away (CPU cost, IPv4 limits), engineering around those limits, and accepting short-term revenue loss for a market-wide shift.
- **Unmetered Mitigation (S024, 2017-09-25):** Ends surge pricing for DDoS attacks once the network was big enough to absorb them. Teaches waiting until scale makes a promise cheap, then making it universal.
- **Introducing Cloudflare Stream (S026, 2017-09-27):** The video market was broken because vendors billed on bandwidth and had no reason to compress. Teaches aligning the price meter with the customer's goal and bundling three vendors into one simple meter.
- **Introducing Cloudflare Registrar (S027, 2018-09-27):** Domains at wholesale cost with no markup, every year. Teaches the broken-market test and pricing a commodity at cost.
- **Announcing 1.1.1.1 (S023, 2018-04-01) and Introducing WARP (S029, 2019-04-01):** Free consumer products that run on the existing network at little added cost and make the core services better. WARP lays out three ways a free product pays: a premium tier, a path to enterprise, and network value.
- **Introducing Cloudflare for Teams (S028, 2020-01-07):** Zero Trust as the other half of IT security, sold in Good, Better, Best tiers, priced low because it runs on the same network. Teaches building for yourself first.
- **Adjusting pricing, introducing annual plans (S011, 2022-11-30):** The first price rise in 12 years, explained as matching billing timing to up-front network costs. Teaches feature roll-down, grandfathering, and annual prepay at the old price.

## Building and restructuring
- **Building For The Future (S009, 2026-05-07):** The cut of more than 1,100 roles as the company reorganized around AI. Teaches cutting once and deeply, telling everyone directly, and generous severance.

## Reliability post-mortems
- **Control plane outage (S033, 2023-11-04), Code Orange tested (S032, 2024-04-08), Thanksgiving 2023 security incident (S034, 2024-02-01), November 18, 2025 outage (S031), Cloudbleed (S035, 2017-03-01), DDoS write-ups (S036, S037, 2013):** Apology first, timeline, root cause, remediation. Teaches planning for whole data centers to fail, Code Orange and Code Red, and how Anycast spreads attacks across the network.

## Content, AI, and policy (off this seat's topic; listed for completeness)
- **Content Independence Day (S010, 2025-07-01):** Blocking AI crawlers by default unless they pay; the crawl-to-click ratio.
- **Abuse policies and termination essays (S012 2022, S013 2022, S017 2017, S018 2019):** Infrastructure should not make editorial calls; he reversed his own earlier terminations in 2022.
- **The Trouble with Tor (S025, 2016) and the patent troll essay (S030, 2017):** Trade-offs between security and anonymity, and never paying nuisance settlements.
