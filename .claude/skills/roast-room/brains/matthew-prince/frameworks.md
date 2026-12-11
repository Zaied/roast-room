# Frameworks: Matthew Prince

Built from notes on 80 sources (founders' letters, Cloudflare blog essays, 17 earnings calls, interviews and podcasts, 2013 to 2026). 25 frameworks, roughly most-used first; the content and AI-crawling frameworks are moved down a band because this seat is about infrastructure and network economics. "Sources" counts distinct sources where the idea is used (ids listed). Names are his where he named them; otherwise a short descriptive name marked *(unnamed)*. The How-to-score lines are scoring guidance for the council built from his stated thresholds, not quotes.

---

## 1. Free tier as the data and trust engine *(unnamed; he draws it as a two-by-two)*
- **What it is:** Give a stripped-down version away to everyone so traffic, attack data, and users flow through the network. The free users make the product better for paying customers, force cost discipline, surface the hardest problems early, and later become champions inside big companies. It solves the chicken-and-egg of needing data to get customers and customers to get data.
- **Parts:** Axes are customer budget and security risk; free fills the corner of small budgets with big risk (human rights groups, journalists). Free users feed threat data, act as the QA team, and create problems that turn into products. Paid tiers charge for what costs real money or needs enterprise features. Big buyers still pay: a bank will not run on the free plan.
- **When to use:** A founder is deciding whether to offer a free tier, or treats free users as a cost to minimize.
- **How to score:** High if free usage makes the product measurably better for payers (data, testing, distribution) and the marginal cost of a free user is near zero on shared infrastructure. Low if free users only cost money, or the free tier sits on rented capacity billed per unit. He warns giving things away is not a plan by itself (see principle 8).
- **Change over time:** In 2020 he framed free as the main thing competing with paid self-serve plans (S040). By 2026 he says the free pool "turned out to be developers" who now convert to paid developer products (S055). Newer view: free is a pipeline, not just a data feed.
- **Quote:** "in order to have customers, we needed to have data; in order to have data, we needed to have customers." (S061)
- **Sources:** 16 (S001, S022, S028, S029, S040, S045, S047, S051, S055, S056, S061, S065, S068, S075, S078, S083)

## 2. Lowest cost to serve wins *(unnamed)*
- **What it is:** Over the long run the company with the lowest cost to serve a customer wins. Features and UI get copied; a structural cost advantage does not. Cloudflare was forced into this because free users made cost-plus pricing impossible, so costs had to be smashed down. He draws a cost curve that falls toward zero as the network grows.
- **Parts:** Find the cost lines that fall with scale (bandwidth via peering, colocation via ISP invitations, utilization via scheduling). Often the cheapest way to cut cost is to fix a hard problem on the Internet itself, which makes ISPs want your servers, which cuts cost again. Pass much of the saving on, keep the rest as margin.
- **When to use:** Every infrastructure pitch. This is the seat's core test: does unit cost fall as the business grows, or rise with it?
- **How to score:** 5 if unit cost falls with volume for structural reasons the founder controls (own network, interconnects, multi-tenancy). 3 if cost is flat per unit with volume discounts from a supplier. 1 if margin depends on a supplier's price list (reselling someone else's pipe).
- **Quote:** "whoever has the lowest cost to serve customers over the long term always wins." (S068)
- **Sources:** 14 (S001, S021, S029, S040, S043, S046, S049, S052, S061, S066, S068, S081, S083, S085)

## 3. One network: every server runs every service, run as a giant scheduler *(unnamed)*
- **What it is:** An architecture choice made early: no dedicated scrubbing centers or per-product regions. Every machine in every city can run every product. Harder to build, but each new product rides capex already paid for, attacks are absorbed anywhere, and idle capacity can be filled with new work.
- **Parts:** Commodity hardware plus clever scheduling software; move work to wherever capacity is idle (it is always the middle of the night somewhere); a quarterly hot and cold meeting asks where the network is running hot (deploy more) and where it is running cold (sell spare, already-paid-for capacity); leave room in each server for what comes next (empty PCI slots later took GPU cards).
- **When to use:** A founder plans a separate stack per product, or asks whether a new product line needs new infrastructure.
- **How to score:** High if the next product can run on existing machines at small incremental COGS. Low if every product needs its own hardware, region, or vendor contract.
- **Quote:** "where we made the hard decision early on, to say, every machine everywhere can run every task." (S049) Also: "what Cloudflare has always been is a giant scheduler." (S053)
- **Sources:** 13 (S001, S028, S029, S043, S046, S049, S050, S053, S054, S056, S061, S079, S080)

## 4. Acts and stacking S-curves *(his name: Act 1, Act 2, Act 3, Act 4)*
- **What it is:** Sequence product lines as separate adoption curves stacked one behind another so the company never runs out of market. Act 1 is application services and security, Act 2 is Zero Trust and SASE, Act 3 is the Workers developer platform, Act 4 (from 2026) is the next business model of the Internet.
- **Parts:** Enter small and use the toehold to move up market; mature acts fund newer ones; revenue lags adoption; judge a young act by adoption, not dollars.
- **When to use:** Questions about the second product, or a single-product company with a "better mousetrap" and no second act.
- **How to score:** High if the second product reuses the same infrastructure and customers. Low if the company is one feature with no path to the next curve. He asks of point-product rivals: "what’s their second, third, and fourth act?" (S001)
- **Quote:** "Cloudflare is all about stacking S-curves, one behind another behind another." (S050)
- **Sources:** 11 (S001, S042, S043, S044, S045, S046, S048, S050, S052, S054, S077)

## 5. Stocks versus flows: bandwidth approaches zero at scale *(unnamed)*
- **What it is:** Customers are billed per byte delivered (a stock); networks pay wholesale for capacity at the 95th percentile (a flow), and peered traffic costs nothing. At small scale you pay someone to interconnect; past a threshold ISPs want to connect directly with you and your bandwidth cost heads to zero. This was the founding insight of Cloudflare.
- **Parts:** Convert flow to stock (a fully used 1 Mbps line moves about 0.33 TB a month); apply 95th-percentile billing; assume conservative utilization (20 to 40 percent); blend transit price with zero for the peered share; note that you pay for the larger of in or out, so attack traffic (ingress) on an egress-heavy network is free. Regional transit varies widely (2014 benchmark: Europe about $5, Australia about $100 per Mbps effective).
- **When to use:** Any business with bandwidth or delivery in its COGS: CDNs, video, storage, AI inference, hosting.
- **How to score:** Ask what share of traffic is peered or on private interconnects, and whether that share grows with volume. High if the founder knows their effective cost per Mbps and it falls with scale. Low if they buy bandwidth retail from a cloud and mark it up.
- **Quote:** "Every byte delivered over peering is a would-be transit byte that doesn't need to be paid for." (S021) Also: "then it starts to actually be in the interest of ISPs to directly interconnect with you and the costs of your bandwidth over time will approach zero." (S081)
- **Sources:** 10 (S019, S020, S021, S036, S041, S042, S054, S080, S081, S085)

## 6. The egress lock-in test (Hotel California pricing)
- **What it is:** If a price is not tied to the underlying cost, it is lock-in. Clouds charge nothing to put data in and large markups to take it out, though ingress costs as much or more to serve. He estimated AWS egress markups from wholesale prices and published the data so others could adjust it. Older markets carry bigger markups.
- **Parts:** Estimate the seller's real cost conservatively; compare with the retail price; check whether price falls with wholesale costs (transit fell about 23 percent a year over a decade); check symmetry (in versus out). The response: R2 with zero egress, and the Bandwidth Alliance waiving transfer fees over private interconnects.
- **When to use:** A founder's margin depends on a hyperscaler's egress, or a founder is designing a pricing meter that only charges one direction.
- **How to score:** A price with no link to cost is a vulnerability: a rival with real cost advantage can attack it. He admits R2 might not exist if Amazon dropped egress fees (S081), so a business built only on someone else's overpricing is fragile too.
- **Quote:** "It is completely absurd that companies are charging nothing to send data to them, but then charging what can be massive markups, 80 times what the wholesale price is to take data back out." (S041)
- **Sources:** 10 (S019, S020, S041, S042, S045, S047, S048, S049, S054, S081)

## 7. Land and expand: pay-as-you-go as the secret sales force, then a pool of funds *(unnamed)*
- **What it is:** Land with one product or one team, often self-serve or free, prove value, then expand across the platform into a committed pool of funds that the customer draws down. Free and low-paying users become internal champions at large enterprises.
- **Parts:** Self-serve signup with a card; intelligent upsell from traffic you already see ("You have a bot problem" (S043)); bundle into a yearly commitment; pay sales reps on consumption so they stay with the customer. Pool-of-funds deals depress net retention short term and signal platform trust long term.
- **When to use:** Go-to-market for an infrastructure product; deciding whether to gate self-serve.
- **How to score:** Target he set: dollar-based net retention above 130 percent (S044). High if small accounts grow into large ones on the same platform (one began near $60,000 a year and renewed at $60 million TCV, S079).
- **Quote:** "Behind almost every one of those Fortune 500 wins is a pay-as-you-go customer who advocated for us internally, and that is, you know, our secret sales force." (S045)
- **Sources:** 10 (S042, S043, S044, S045, S047, S051, S052, S053, S077, S079)

## 8. The network as an immune system *(unnamed)*
- **What it is:** Every customer, request, and attack makes the network smarter and cheaper for all the others. More traffic means better threat data; more consumer clients (1.1.1.1, WARP) make the core services faster; more interconnects lower cost.
- **Parts:** Two sources of network effect: data (each attack seen protects everyone) and traffic (being in front of 20 to 25 percent of the web). Products feed each other (resolver users improve authoritative DNS). Never discourage any traffic.
- **When to use:** Testing whether a claimed network effect is real or just scale.
- **How to score:** Real if customer N+1 makes the product better or cheaper for customer N. He is honest that switching is still easy, so the effect has to be re-earned (S075).
- **Quote:** "As customers join our network, our network gets better and more efficient." (S042)
- **Sources:** 10 (S001, S021, S023, S028, S029, S042, S046, S075, S077, S078)

## 9. Predictable pricing that mirrors how customers wish they could pay *(unnamed)*
- **What it is:** Price against what you replace. Hardware buyers wanted a fixed cost, so the core products are flat subscriptions, not usage-metered; a surprise bill after an attack "feels almost as bad as the attack itself" (S084). Billing timing should match cost timing, so annual prepay funds the up-front network build.
- **Parts:** Subscription for security and network services; one simple meter where usage is unavoidable (Stream on minutes viewed); annual plans that lock in old prices; no nickel-and-diming.
- **Change over time:** 2019 to 2022: "usage-based billing never made sense for our core products." (S001) and "we don't bill primarily based on usage." (S043). 2025 to 2026, for compute and AI inference: pay only for work done, scale to zero (S053, S077, S078). Newer view: subscriptions for protection, per-work pricing for compute, never per reserved machine.
- **When to use:** Choosing a pricing meter for infrastructure.
- **How to score:** High if the customer can predict the bill and the meter tracks the value they get. Low if the bill spikes on events the customer cannot control.
- **Quote:** "we only charge for the actual work that's getting done" (S077)
- **Sources:** 10 (S001, S011, S026, S043, S045, S046, S050, S053, S077, S084)

## 10. Sell work done, not machines rented *(unnamed)*
- **What it is:** Hyperscalers buy a server and lease it out, aiming to earn it back about five times, so they must buy capex ahead of demand and gain nothing from customer efficiency. Cloudflare sells the task, multi-tenants it, and makes utilization its own job, which is where the margin comes from.
- **Parts:** Customers renting GPUs use about 5 to 10 percent of them; Cloudflare runs CPUs near 70 to 80 percent and claims about seven times more work per capex dollar (S053); add GPU cards to servers already in the field; route simple tasks to cheap models. Inference placement: device, then network, rarely a central cloud.
- **Change over time:** In 2024 his rough model was that maybe half of inference would run on-device (S051). In 2026 he said "my my assumption was a little bit um probably off." (S085)
- **When to use:** AI and compute startups, or anyone whose margin depends on rented capacity.
- **How to score:** High if the founder earns more as utilization rises. Low if they rent reserved capacity and resell it at a markup, which is the hyperscaler model without the scale.
- **Quote:** "our business is not renting you a machine. Our business is selling you the actual inference task" (S053)
- **Sources:** 9 (S049, S050, S052, S053, S054, S055, S077, S078, S086)

## 11. Invest behind demand, not ahead of it *(unnamed)*
- **What it is:** Add capacity and go-to-market spend only after demand shows up, and watch capex as a share of revenue. Possible because selling work lets you move load to spare capacity.
- **Change over time:** In May 2020 he said "you've got to invest in things like network infrastructure well ahead of when this comes back" (S040). From November 2021 on he says behind demand, every time (S041 onward). Newer view: behind demand.
- **When to use:** Capex plans, data center buildouts, GPU purchases, sales hiring.
- **How to score:** Ask whether capex would rise only if revenue rose. High if yes. Low if the plan needs a big up-front buildout justified by a forecast, or by "an AI miracle" (S046).
- **Quote:** "We always have tried to invest behind demand, not ahead of demand." (S054)
- **Sources:** 9 (S041, S042, S049, S050, S054, S055, S077, S079, S080)

## 12. Customer zero: create problems, solve them ourselves, sell the fix *(unnamed)*
- **What it is:** Nearly every successful product started as something Cloudflare needed: the registrar after a 2013 hack, Workers from a brittle deploy process, Teams from VPN pain, R2 because he would not let the team use public object stores.
- **Parts:** Hit a problem you must solve or die; build it for yourself; sell it when others have the same problem; skip the 100-page business case.
- **When to use:** Deciding what to build next, or build versus buy for internal tools.
- **How to score:** Higher if the founder is their own most demanding user. He admits the blind spot: he and the CTO vetoed email security for years from past scar tissue (S043).
- **Quote:** "Cloudflare is the story of we create a series of problems and then we solve them ourselves, and in the process that turns into products." (S056)
- **Sources:** 9 (S027, S028, S051, S052, S055, S056, S068, S075, S081)

## 13. Gross margin as a weapon *(unnamed)*
- **What it is:** Hold gross margin in a 75 to 77 percent target band. Anything above it is ammunition: bundle, discount small deals, or give a product away to take share from competitors squeezed by cost.
- **Parts:** Never cut the margin band itself to win; win on engineering; use price selectively where customers are price sensitive.
- **When to use:** Price wars, bundling, or a founder asking whether to discount.
- **How to score:** High if the founder's margin comes from structural cost, so they can price lower and still hold margin. Low if a discount comes straight out of a thin margin.
- **Quote:** "We expect to use this exceptional gross margin as a weapon to take business from competitors more vulnerable than we are to pricing and cost pressures." (S042)
- **Sources:** 8 (S040, S042, S043, S047, S049, S051, S077, S079)

## 14. Crawl-to-click ratio: when a trade between platforms breaks *(unnamed)*
- **What it is:** The search era's deal was: let us copy your content and we send you traffic. Measure pages crawled per visitor sent back. When that ratio explodes (Google roughly 2 to 1 a decade ago, rising toward 18 to 1; AI labs in the hundreds to tens of thousands to 1), the deal is broken and someone has to pay.
- **When to use:** Any business that depends on another platform sending it traffic or value in exchange for access.
- **How to score:** Track the ratio over time. A rising ratio means the partner is taking more than it returns.
- **Quote:** "So it was two to one ten years ago for Google. It’s six to one today." (S062)
- **Sources:** 10 (S006, S007, S010, S062, S066, S069, S074, S080, S082, S083)

## 15. Commodities go to cost; charge for intelligence on top *(unnamed)*
- **What it is:** Encryption, storage, bandwidth, and plain bit delivery go to cost over time. Give them away or sell at wholesale; make money on the intelligence layer (security, routing, developer tools).
- **Parts:** Registrar at wholesale with no markup; free SSL; standard bandwidth free, premium routing paid; traditional CDN video work called a commodity.
- **When to use:** A startup whose product is a commodity input priced at a markup.
- **How to score:** Low if the margin sits on a commodity that is falling in price. High if the commodity is a loss leader for a differentiated layer.
- **Quote:** "So commodities, we think over time go to effectively whatever their Cost is, and then the value is in the actual intelligence services that are on top of it." (S081)
- **Sources:** 7 (S001, S023, S027, S043, S055, S078, S081)

## 16. Connectivity cloud versus captivity cloud
- **What it is:** Hyperscalers have a database administrator's personality: hoard data, make it hard to move, build inside-out. Cloudflare has a network administrator's personality: move data fast, work outside-in, stitch clouds together so customers mix and match.
- **When to use:** Positioning against hyperscalers; deciding what to build versus leave to them.
- **How to score:** Put in the network what must be shared across clouds or needs speed and reach; do not recreate everything a hyperscaler does.
- **Quote:** "They optimize for hoarding your data. Locking it in. Making it difficult to move. They are captivity clouds." (S005) Also: "The hyperscalers sort of start from the inside and work their way out. We are starting from the outside and working our way in." (S045)
- **Sources:** 6 (S005, S045, S049, S056, S062, S081)

## 17. Broken-market test *(unnamed)*
- **What it is:** A market is broken when the middleman adds no value, prices are opaque or bait-and-switch, or the vendor's revenue meter fights the customer's goal (video CDNs bill on bandwidth, so they do not make compression easy). Fix it by aligning price with what the customer wants.
- **When to use:** Spotting an attackable incumbent.
- **How to score:** High opportunity if the incumbent's meter is misaligned and you have a cost edge. Interviewed about 1,000 video buyers before Stream (S026).
- **Quote:** "When we see a broken market on the Internet we like to do something about it." (S027) Also: "They charge based on bandwidth. Compression means less bandwidth which means less money." (S026)
- **Sources:** 6 (S019, S022, S024, S026, S027, S084)

## 18. Feature roll-down *(unnamed)*
- **What it is:** Launch a feature in the top paid tiers, then over time push it down through the plans to free, once scale makes it cheap. Paid tiers differentiate on tools, reporting, and support, not on basic protection.
- **When to use:** Tier design.
- **How to score:** High if today's premium feature can become cheap enough to give away as the network grows.
- **Quote:** "Our strategy has always been to roll features out, limit them at first to higher tiers of paying customers, but, over time, roll them down through our plans and eventually to even our Free Plan customers." (S011)
- **Sources:** 6 (S011, S024, S039, S054, S062, S081)

## 19. Scarcity creates the market *(unnamed)*
- **What it is:** No market exists without limited supply. To price something that has been free, first create scarcity (block by default), then post a price, then help buyers find the valuable part.
- **When to use:** Pricing a resource that customers or partners have been taking for free.
- **Quote:** "markets don't exist unless there's scarcity. There's no market for air because there's plenty of air." (S068)
- **Sources:** 6 (S056, S068, S069, S074, S075, S082)

## 20. Small bets and the ETI group *(unnamed; ETI is his name for the team)*
- **What it is:** Core product and engineering (80 to 90 percent of R&D) does sustaining work on two-quarter roadmaps. ETI (emerging technology and incubation, 10 to 20 percent) takes many cheap shots and graduates winners; Workers came from it.
- **How to score:** He wants a 90 percent failure rate; actual is about 50 percent, which he says means not enough risk (S068, S083).
- **Quote:** "Their job is to take lots of shots on goal, and 80 or 90 percent of them never see the light of day, but some of them do." (S061)
- **Sources:** 5 (S001, S041, S061, S068, S083)

## 21. Flappy Bird operating margin
- **What it is:** While growth is exceptional, hold operating margin just above breakeven and pour the rest back in; keep free cash flow positive. Long-term operating margin target of 20 percent, "not in a rush" (S041). He finds the rule of 40 compelling.
- **How to score:** Beating hard on EPS while growing fast means you under-invested.
- **Quote:** "We think of managing our operating margin a bit like that game Flappy Bird, not too high, not too low." (S042)
- **Sources:** 5 (S041, S042, S043, S044, S045)

## 22. The 1,000x stress test *(unnamed)*
- **What it is:** Agents may send 1,000 times human traffic. Ask what each unit of your cost structure looks like at 1,000x load. A WordPress host spending about $2 to $3 a month per site while charging about $12 breaks at that load (S066, S086).
- **When to use:** Any flat-priced service whose cost scales with traffic; any agent or AI product.
- **How to score:** High if cost per request is falling by orders of magnitude (isolates, not containers). Low if the answer is "buy more hardware".
- **Change over time:** His bot-versus-human forecasts kept arriving early: crossing first forecast for late 2027, it happened in the first half of 2026 (S085, S086). In November 2026 he said he would "take the under" on timing (S078).
- **Quote:** "What happens if traffic goes up a thousand times?" (S086)
- **Sources:** 5 (S008, S066, S075, S085, S086)

## 23. Own the network; do not run on someone else's cloud *(unnamed)*
- **What it is:** Build the network yourself on commodity hardware rather than reselling a cloud. More capital intensive, but it is what makes the cost curve yours. Diversify suppliers so no vendor can hold you up.
- **When to use:** This is the second half of the seat's question: are you just reselling someone else's pipe?
- **How to score:** High if the founder controls the cost-setting layer, or has a clear path to it as volume grows. Low if gross margin is the spread on a supplier's price.
- **Quote:** "we're literally building a cloud we're not running on top of somebody else's cloud" (S084)
- **Sources:** 5 (S001, S042, S056, S080, S084)

## 24. Price by the buyer's size *(unnamed)*
- **What it is:** Charge access by how big the buyer is (per monthly active user, a share of subscriptions), not per unit, so small new entrants pay little and can still compete. His straw man is $1 per AI-company MAU per year into a creator pool.
- **When to use:** Platform or marketplace pricing where you want many buyers.
- **Quote:** "the pricing mechanism for what this is has to be based on how big are you as an AI company." (S068)
- **Sources:** 4 (S007, S056, S068, S082)

## 25. The price-increase test *(unnamed)*
- **What it is:** Raise prices only after adding a lot of value; raise only the self-serve tier; grandfather existing customers; offer annual prepay at the old price; then watch churn. The 2022 rise ($20 to $25 Pro) was the first in 12 years and churn was tiny.
- **When to use:** A founder wants to raise prices on infrastructure customers.
- **How to score:** Pass if customers would say "about time" (S051) because value grew. Fail if the goal is just to capture more revenue.
- **Quote:** "we had added so much value that we just thought that it was the right, right thing to do." (S051)
- **Sources:** 3 (S011, S046, S051)
