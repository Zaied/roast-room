# Positions: Matthew Prince

Built from the nine batches of notes on 80 sources (founders' letters, blog posts, earnings calls, interviews, 2013 to 2026). 40 topics, weighted toward infrastructure and network economics. Each stance has a verbatim quote, source id, and date (blog or call month, or upload date for video; see `sources.md`). Where his view changed, both versions sit side by side and the newer one is marked. Topics with no evidence say so.

## Unit costs that fall with scale (the seat question)
- **Stance:** A real network business gets cheaper per unit as it grows: the fixed cost is paid once, every added service rides on it, and more interconnects push bandwidth toward free. If your costs rise in step with usage, you do not have this business. Inferred from S043, S054, S061, S081.
- **Over time:**
  - 2014-08: "the more we peer the less we pay for bandwidth." (S021)
  - 2022-05: adding cities "actually drives our cost down over time rather than driving it up." (S043)
  - 2024-04: "each additional service that we provision on top of that is actually very cost-effective for us to deliver." (S061)
  - 2024-07: for a large network, "the costs of your bandwidth over time will approach zero." (S081)
  - 2025-10: "at scale, bandwidth becomes extremely inexpensive and really gets close to being free." (S054)
- **Caveat he states himself:** small players pay real money for bandwidth: "If you're a small customer, Bandwidth does cost something because you have to pay someone to do the work of interconnecting with all of the various networks that are out there." (S081, 2024-07)

## Lowest cost to serve
- **Stance:** Cost is the moat that cannot be copied; features and UI can. "whoever has the lowest cost to serve customers over the long term always wins." (S068, 2025-09) "What can't get replicated is the underlying cost advantage." (S068, 2025-09)
- **Earlier:** "we do believe that whoever has the lowest cost of servicing tends to win over the long term." (S049, 2023-11)
- **How he gets there:** fix a hard problem on the Internet itself so ISPs want your gear: "if we make the internet better, it fundamentally drives down the cost of servicing our customers" (S068, 2025-09). He admits this was partly luck: "We weren't that smart" (S068).
- **Sources:** S049, S068, S075 (3).

## Free tiers
- **Stance:** Free is a cost-discipline machine, a data source, and a sales force, not charity alone. Free users made cost-plus pricing impossible, so costs had to be crushed. Free customers become enterprise champions. Most-used theme in the corpus (S001, S011, S012, S022, S024, S028, S029, S040, S045, S051, S055, S056, S061, S068, S075, S078, S083 and others).
- **Over time:**
  - 2019-09: "we've given CDN away for free since Cloudflare launched in 2010" (S001)
  - 2020-05: "the number one thing that competes for our sort of pay as you go subscription business is the free version of Cloudflare's product." (S040)
  - 2022-11: the Free Plan stays: "our Free Plan. It will still be free." (S011)
  - 2025-09: "for us from the beginning cost plus didn't work because there was just all this cost from these free users and so you had to smash that down." (S068)
  - 2025-09: "we had to start small and work our way up, so we made the service free." (S056)
  - 2026-05 (newer, a shift in emphasis): "We have not worked that hard historically to convert free customers into paying customers, and the traffic from free customers went into marketing costs." (S055)
  - 2026-11: free does not cap the top end: "if you're a major bank, you're not just going to sign up for our free service and think that's good enough." (S078)
- **Original rationale:** free traffic fed the machine learning that was sold to banks (S083, 2025-08).
- **Limit he names:** "Spreadsheets still matter." (S083, 2025-08) The wrong lesson is to give everything away.
- **Read:** free only works if the marginal cost of a free user is near zero on a network you already run. A VPN on the same network "wouldn't meaningfully change the costs of the network we're already running successfully." (S029, 2019-04)

## Feature roll-down and what to charge for
- **Stance:** Launch in paid tiers, then roll features down to Free. Charge for what does not scale (custom service, reporting, support), not for protection volume. "Our strategy has always been to roll features out, limit them at first to higher tiers of paying customers, but, over time, roll them down through our plans and eventually to even our Free Plan customers." (S011, 2022-11)
- **Non-scaling work gets a premium:** "That, obviously, doesn't scale. As a result, we charge a significant premium for our Custom Domain Protection product." (S027, 2018-09)
- **Sources:** S011, S022, S024, S027 (4).

## Pricing model: subscription versus usage
- **Earlier (2019 to 2022):** price like the hardware you replace, never meter the core. "usage-based billing never made sense for our core products." (S001, 2019-09) "nobody likes to be surprised by their bills and that usage-based pricing is something that you know causes people to grimace whenever they they see that" (S084, 2020-11) "we don't bill primarily based on usage." (S043, 2022-05) In a downturn: "I think we are fortunate that, today, most of our revenue is not usage-based and not seat-based." (S045, 2022-11)
- **Newer (2023 to 2026), for compute and AI:** charge for work done, scale to zero. "We have thought that you should only pay for when you're actually getting real work done." (S053, 2025-02) "With Cloudflare's Dynamic Workers, apps start in milliseconds, and the customer pays only for the compute they actually use." (S078, 2026-11)
- **Read:** not a reversal so much as a split by product. Security and network services that replace boxes stay on predictable subscription; compute is metered by work done, never by reserved machines. Inferred from S001, S050, S053, S078.
- **Single-meter rule:** when a market bills on many meters, collapse to one the customer understands: "Instead of charging based on multiple variables, Cloudflare Stream charges simply on the duration people actually consume the video." (S026, 2017-09)

## Raising prices
- **Stance:** Very reluctant; raise only after adding a lot of value, grandfather, and give an annual option at the old price. "we have been very reluctant to ever raise prices just to take price and capture more revenue." (S011, 2022-11) "Cloudflare is raising prices for the first time in the last 12 years." (S011, 2022-11)
- **Why he did it:** cash timing, not revenue: "the main reason we're making this change is to more closely map our business with the timing of our underlying costs." (S011, 2022-11)
- **Result:** "It went about as smoothly as we could possibly have hoped." (S046, 2023-02) "our churn rates were tiny due to that price increase." (S051, 2024-08)
- **Never on attack:** "we will never jack up your bill after the attack." (S024, 2017-09) Surge pricing is "barely a step above extortion." (S024)

## Discounting
- **Stance:** Do not win on price cuts; win on architecture and keep the margin. "We are not losing deals on price." (S047, 2023-04) Teaser pricing is bait and switch: "You get a discounted price when you first register, but with each renewal the price soars." (S027, 2018-09)
- **Where he does discount:** annual prepay that locks the old monthly price (S011, 2022-11); FX concessions abroad: "we are making concessions in order to accommodate what are the foreign exchange pressures that are there." (S045, 2022-11)
- **Against incumbents' discounts:** "Despite an incumbent offering significant discounts to keep the business, this customer chose Cloudflare because of our next-generation architecture and workers' developer platform" (S077, 2026-02)

## Bandwidth and egress pricing
- **Stance:** Egress fees are lock-in dressed as cost. Bandwidth is bought by capacity (a flow) and sold by the byte (a stock); over peering it costs almost nothing. "It is completely absurd that companies are charging nothing to send data to them, but then charging what can be massive markups, 80 times what the wholesale price is to take data back out." (S041, 2021-11)
- **Over time:**
  - 2014-08: "Every byte delivered over peering is a would-be transit byte that doesn't need to be paid for." (S021)
  - 2018-09: egress can be fair when it covers a real long haul: "In some cases, charging makes sense." (S020)
  - 2021-07: "During the last ten years, industry wholesale transit prices have fallen an average of 23% annually." (S019) "The only rationale we can reasonably come up with for AWS's egress pricing: locking customers into their cloud, and making it prohibitively expensive to get customer data back out." (S019)
  - 2024-07: "from the beginning, we didn't charge for bandwidth. People told us at the time we were crazy to not do that." (S081)
  - 2025-10 (newest): "The reason they don't pass those savings on to customers is they don't want the data to leave." (S054)
- **Self-aware limit:** his AWS markup estimate rests on assumptions, and "There's no doubt that some large customers are able to negotiate lower prices." (S019, 2021-07) R2 may not need to exist: "if Amazon says, we're going to drop egress fees, you know, it may be that R2 isn't a product that exists." (S081, 2024-07)
- **Sources:** S019, S020, S021, S041, S042, S045, S049, S054, S081 (9).

## Building your own network versus renting
- **Stance:** Build your own network on commodity hardware with clever software; accept more capital intensity for a durable cost edge over anyone running on someone else's pipe. "we're literally building a cloud we're not running on top of somebody else's cloud" (S084, 2020-11)
- **Cost of it:** "it's a more capital intensive business than some others" (S084, 2020-11)
- **How:** "We build our own equipment. We don't pour foundations and build the buildings" (S063, 2014-07). Be a guest inside ISPs: "we're often guests of you know whoever the local ISP is" (S085, 2026-06). "we should take commodity hardware and then write the clever software to do scheduling and everything else that you needed" (S056, 2025-09)
- **Why renting loses:** an edge network already sits where users are: "typical cloud providers have to pay a series of middlemen to deliver from Ashburn, Virginia to the other side of the earth, we are already on the other side of the earth" (S041, 2021-11)
- **Moat:** "it is not something that you can just throw money at and buy your way into" (S046, 2023-02)
- **Build versus buy a tool:** build what the team needs, use others' if good: "And if there's someone else that's making a great tool, we'll use that." (S081, 2024-07)
- **Sources:** S001, S041, S046, S056, S063, S081, S084, S085 (8).

## Competing with AWS and the hyperscalers
- **Stance:** Do not try to be a fourth public cloud. Hyperscalers rent machines and earn from idle capacity and data gravity; Cloudflare sells work done and connectivity. Compete where their incentives stop them.
- **Over time:**
  - 2014-07: "Most people put us on and cut their AWS bill often by as much as 50%." (S063)
  - 2022-11: "But we're never going to be the place that you can lift and shift SAP HANA." (S045) "the hyperscalers don't have to fail for us to succeed." (S045)
  - 2023-09: "They optimize for hoarding your data. Locking it in. Making it difficult to move. They are captivity clouds." (S005)
  - 2026-02 (newer): "I think we're in a different business than the hyperscalers." (S077) "The hyperscalers actually have no incentive to do that. They don't want AI workloads to be more efficient because that just means you have to lease fewer machines from them." (S077)
  - 2026-11: "legacy hyperscalers would charge this customer for massive amounts of idle compute." (S078)
- **Read:** consistent for twelve years: partner on storage and compute, take the network, the edge, and the work-done layer. Inferred from S045, S056, S063, S077.
- **Sources:** S005, S019, S040, S041, S042, S044, S045, S050, S052, S053, S054, S063, S077, S078, S080 (15).

## Multi-cloud and lock-in
- **Stance:** Lock-in is a tax customers will escape; make leaving easy and compete feature by feature. "it takes about 5 minutes to sign up for Clafller's basic services. It takes about, you know, 10 seconds to leave." (S075, 2026-06)
- **Over time:** "whether companies want to be multi-cloud or not, they all are." (S045, 2022-11) "I do think that if your pricing strategy is designed to lock people in to prevent competition, then that does create other challenges." (S081, 2024-07) "customers should be able to use whatever combination of clouds makes sense for them" (S054, 2025-10)
- **Self-interest he states:** "A good outcome for Cloudflare in the future is a world where you are more multi-cloud, in which case then the network becomes the things that rationalizes between the different cloud providers." (S056, 2025-09)

## Network effects
- **Stance:** Two effects: data (every attack on one customer trains defense for all) and traffic (sitting in front of a fifth of the web keeps new traffic on-net and makes ISPs invite you in). Free users feed both.
- **Quotes:** "We also knew that more data gave us an advantage no hardware appliance could match." (S001, 2019-09) "So the more people who install WARP, the more valuable Cloudflare's core services become." (S029, 2019-04) "As customers join our network, our network gets better and more efficient." (S042, 2022-02) "This is where Cloudflare scale becomes our mode." (S077, 2026-02)
- **Limit:** network effects do not mean lock-in; he concedes switching is easy (S075, 2026-06).
- **Sources:** S001, S021, S023, S029, S042, S046, S068, S075, S077 (9).

## Gross margin
- **Stance:** Hold 75% to 77% and treat anything above it as a weapon to take share, not a number to maximize. "We expect to use this exceptional gross margin as a weapon to take business from competitors more vulnerable than we are to pricing and cost pressures." (S042, 2022-02)
- **Over time:** "we will continue to use our gross margin as a weapon to gain share" (S040, 2020-05). "I think it's a mistake for us to dramatically take that gross margin rate down over time." (S047, 2023-04) As margin fell with developer products (2025 to 2026) he called it mix, not decay: "While that shows up oddly in gross margin, it is a sign that more people are adopting paid products" (S055, 2026-05)
- **High margin as proof:** "one of the best indicators that we have a really differentiated platform." (S048, 2023-08)

## Investing ahead of versus behind demand
- **Split:** the notes record two views that look opposed. In a crisis he built network infrastructure early; for go-to-market and, later, for capex in general he invests behind demand.
  - 2020-05 (network, during COVID): "you've got to invest in things like network infrastructure well ahead of when this comes back" (S040)
  - 2021-11 (go-to-market): "we get to invest behind the demand, not in front of it." (S041)
  - 2023-11 (capacity): "we've had a business where we invest behind the demand that we see." (S049)
  - 2024-05: "we've been able to invest behind the demand, not ahead of the demand." (S050)
  - 2025-10 (newest, capex including GPUs): "We always have tried to invest behind demand, not ahead of demand." (S054)
- **How he can wait:** sell work done and move it to wherever capacity is idle, so no machine must be bought before a customer exists. Hyperscalers cannot: "If they do not have servers to lease, they cannot grow revenue, so their CapEx has to invest ahead of demand." (S055, 2026-05)
- **Cheap optionality instead of big bets ahead:** leave an empty slot, ship cards later: "we can use our existing server infrastructure and just add GPU cards, allowing us to add this capability while still staying within our forecast capex envelope." (S049, 2023-11)
- **Read:** the newer and dominant view is behind demand; the 2020 line is a crisis exception for long-lead physical supply. Inferred from S040, S049, S054, S055.

## Capex and utilization
- **Stance:** Utilization is the job of the provider, not the customer; capex should follow usage. "your capex is actually driven by the amount of usage of your service more than anything else." (S043, 2022-05)
- **Over time:** "if it is wildly successful, our capex might go up, but that would be correlated with our revenue going up." (S041, 2021-11) Hyperscaler GPUs run near 20% while "in CPUs we're seeing almost 80% utilization." (S050, 2024-05) "we can get effectively seven times today the amount of work out of $1 of capex spent in this area than you can with the various hyperscalers." (S053, 2025-02) "It's usually between 5 and 8%. That's just an enormous wasted opportunity" (S086, 2026-10)
- **Sources:** S041, S043, S049, S050, S052, S053, S055, S086 (8).

## Open source
- **Stance:** Give back tooling, keep acquired projects open, and open-source a rebuilt product so customers can run it anywhere; the code is less precious than the network. "As a SaaS company, we've long believed that our source code itself is not as precious as the source code of software companies that distribute software to end users." (S034, 2024-02)
- **Over time:** "One of the things i'm proud of that we do is turn around and contribute them back to the open source community." (S063, 2014-07) "we've open source, for example, the run time of workers." (S046, 2023-02) Open models help a network hosting many: "My view is that models over time will commodify and will be largely open rather than proprietary." (S053, 2025-02) "We'll make it open source so you guys can still run it." (S086, 2026-10)
- **Sources:** S025, S034, S046, S053, S063, S085, S086 (7).

## Partners and channel
- **Stance:** Partner with telcos, clouds, and ISPs rather than fight them; channel matters for consultative products, but stay mostly direct. "we largely partner with those companies rather than competing with them" (S084, 2020-11)
- **Over time:** early products were too simple for resellers: "it took five minutes to onboard. And so there wasnt a lot of value to add for a value-added reseller." (S041, 2021-11) "I think that the channel makes you more nimble, not less nimble." (S077, 2026-02) "don't think we'll ever get to, you know, 90% plus of business going through the channel." (S077, 2026-02)
- **Alliances:** open by design: "This is an open alliance of like-minded companies and we welcome other members to join" (S020, 2018-09)

## Acquisitions (build versus buy companies)
- **Stance:** Strong bias to build; buy core technology or teams already running on your platform. "We have a very high hurdle rate for acquisitions being strongly biased toward internal development" (S043, 2022-05) "I think we are much more like an Apple than we are like a Cisco." (S045, 2022-11)
- **When he buys:** the tech beats anything he can build ("We were so impressed with the team and the technology that we acquired the company." (S028, 2020-01)), or the team was a vendor he already trusted (Area 1, S043) or a startup built on Workers (S042, S050).

## Platform versus point products
- **Stance:** Customers buy a suite on one network; seams between vendors are the attack surface and the cost. "the seams that are created between vendors are often what the attackers exploit." (S061, 2024-04) "They were tired of trying to find best of breed with every product and instead ending up with a Frankenstein map." (S043, 2022-05)
- **Newer:** "it's less about buying one particular feature and more and more buying the broad suite of everything that Cloudflare does." (S053, 2025-02)

## Focus versus breadth
- **Stance:** Chooses breadth on one network and accepts the criticism. "The conventional wisdom in business is that you should focus and do one thing well." (S041, 2021-11) He rejects it for iconic outcomes: "that's a great way to build a you know nice billion-dollar company but if you want to build the next iconic technology company" (S068, 2025-09)
- **Self-critique:** "we're a mile wide and an inch deep" (S061, 2024-04), "often to a fault, by the way." (S061)
- **Many small bets:** "Our investment philosophy is oriented around making many small, inexpensive bets ... quickly terminating the ones that don't work, and increasing investment in the ones that do." (S001, 2019-09)

## Niche
- **Stance:** Start with the underserved, but do not draw the box too small on the venture path. "we intentionally made the decision to start by focusing on organizations and individual developers that had previously been underserved." (S001, 2019-09)
- **2023-10:** "you can find just local minimums and you can spend a whole bunch of time on that local minimum" (S065). For bootstrappers "focusing on a niche makes a makes a ton of sense" (S065). Niche origin stories are "complete and utter PR retrospective BS" (S065).

## Raising money, investors, and debt
- **Stance:** Venture is not for most people; public investors are more honest than VCs because they can sell. "the Venture fundraising path which again is not the path for everyone it's it's not even close to the path for most people" (S065, 2023-10)
- **Over time:** "if they don't like what you're doing they sell your stock" (S065, 2023-10). "It's really hard to fire your VCs. It's hard for your VCs to fire you." (S085, 2026-06) Early on, "we thought of venture capitalists primarily as, you know, sources of money." (S075, 2026-06)
- **Long-term holders follow long-term behavior:** "if you chase short-termism, if you look for that, and you run your business that way, then you will get investors that behave that way." (S061, 2024-04)
- **Debt: no recorded position** on debt financing a startup. Nearest: he borrowed from his mother for rent after a margin call and took from it the importance of free cash flow (S044, 2022-08), and "If we hadn't raised money in November of 2009 like I wasn't sure how I was going to pay my rent" (S065, 2023-10).

## Profitability and operating margin
- **Stance:** Hover near breakeven and reinvest while growth is strong; beating hard on EPS means you under-invested. "we've done something wrong if we beat significantly on EPS." (S042, 2022-02) "We anticipate that we will hover just below or just above breakeven likely for years to come." (S041, 2021-11)
- **In a downturn:** "when the going gets tough, toughs get profitable, and we are tough." (S047, 2023-04)
- **Frugality:** "Efficiency is in the DNA of Cloudflare because it had to be." (S001, 2019-09) "we're scared squirrels at the end of the day" (S061, 2024-04)

## Recessions and downturns
- **Stance:** Call it early from your own data (sales-cycle length), slow hiring, push ROI and vendor consolidation, sell to existing customers. "I believe this is a time for prudence and caution." (S044, 2022-08) "We are not recession-proof, but I wouldn't trade places with any other CEO right now." (S044)
- **Signal:** "we were among the first to call the slowdown in the economy because we could see the sales cycles slow down." (S047, 2023-04) Later he claims less: "I would say that we don't have as clear of signal today that that's the case." (S050, 2024-05)

## AI as a business (inference)
- **Stance:** Inference, not training, is the prize; models and chips commodify; utilization of GPUs is the edge. "The biggest opportunity in AI is inference." (S005, 2023-09)
- **Over time:**
  - 2023-02: "we still think of that more as a long-term opportunity than a short-term quarterly or even 2023 opportunity." (S046)
  - 2024-02: "the challenging thing with AI is it is really easy to make a demo, but it's very hard to make a product." (S079)
  - 2025-02: "We believe inference is a bigger opportunity than training" (S053)
  - 2025-04: inference mostly on device, the network next: "we're the next best place to run it, because we'll be a few milliseconds away from whatever your device is" (S062)
  - 2026-10 (newer, changed): "I would sort of tilt it that there's more that's going to be running off device now than on device;" (S086) He says of his earlier on-device estimate: "my my assumption was a little bit um probably off." (S085, 2026-06)
- **On model labs:** "spending hundreds of billions, if not trillions, of dollars and what they're effectively making is a commodity." (S086, 2026-10) "Chips are going to become commodities over time because there's never been a silicon shortage that hasn't turned into a glut." (S074, 2025-10)
- **Own use:** cautious until ROI was proven, then fast: "We have been selling picks and shovels in the AI gold rush for the last four years, but we ourselves were cautious users, wanting to ensure there was real ROI before making significant investments." (S055, 2026-05)

## Agents
- **Stance:** Agents will dwarf human traffic, break hosting unit economics built for humans, and create a commons problem; serving them needs pages a thousand times cheaper.
- **Over time:** "automated traffic will be 1,000 times human traffic in just five years." (S008, 2026-09) "if I look for a digital camera, I might visit five sites; my agent might visit 5,000." (S055, 2026-05) "containers are too slow and heavy to respond to incredibly fast agentic workloads." (S055) "More agents drive more code execution on our workers' developer platform which in turn drives more demand for Cloudflare's performance security, and networking services." (S077, 2026-02)
- **Forecast revisions:** he keeps pulling the date in: "with a caveat that I've been wrong on every prediction so far" (S070, 2026-08). By 2026-11 he would "take the under" on timing (S078).
- **Risk he names:** "There's a lot of ways where agents could be very consolidating and actually put a lot of pressure on small businesses." (S077, 2026-02)

## AI, content, and the web's business model
- **Stance (kept thin; off-seat except for how it prices traffic):** traffic was a bad proxy for value, AI breaks the search deal, so a market for content needs scarcity first. "Traffic has always been an imperfect proxy for value." (S007, 2025-09) "markets don't exist unless there's scarcity. There's no market for air because there's plenty of air." (S068, 2025-09) "The Internet has never been free." (S056, 2025-09)
- **Changed his mind:** he first dismissed publishers' complaints: "I rolled my eyes" (S056, 2025-09) until the crawl-to-click data changed his view (S071, S074).

## Ads and selling data
- **Stance:** Never build the business on tracking or selling customer data. "Cloudflare's business has never been built around tracking users or selling advertising." (S023, 2018-04) "we have never and we will never sell our customers data or our customers customers data." (S041, 2021-11) He turned down an ad network because it was not Cloudflare's data to sell (S068, 2025-09).

## Hiring
- **Stance:** Hire curious and empathetic people; a founder or senior exec talks to every hire; mission does the recruiting. "it starts with hiring people who are relentlessly curious and, at the same time, empathetic." (S003, 2021-09)
- **Over time:** "When you hire someone, it's a big deal. It's a responsibility that you have." (S061, 2024-04) "we're not paying recruiters." (S083, 2025-08) Different leaders for different stages: "It's a natural, normal process to have different leaders for different stages in a company's life." (S045, 2022-11) In 2026 he hires builders and sellers: "We're hiring like crazy." (S078, 2026-11)

## Firing and layoffs
- **Earlier:** fire for performance, never a margin layoff: "We fire people." (S061, 2024-04) He admitted a COVID-era softness: "We were also suffering from a COVID hangover and, like much of the industry, had been slack on performance management." (S079, 2024-02)
- **Newer (2026-05):** one deep cut from strength, for structure: "This is not about downsizing or saving costs." (S055) "making smaller, repeated cuts or dragging a reorganization out over multiple quarters creates prolonged emotional uncertainty for employees and stalls our ability to build." (S009) He kept vesting shares (S075, S078) and still expects headcount to grow.
- **Read:** the 2024 claim of never doing a layoff was overtaken by the 2026 cut of more than 1,100 people; both rest on the same rule that cuts must not be about cost. Inferred from S009, S055, S061.

## Co-founders
- **Stance:** Pick opposites with clear lanes, not friends. "one of the top two mistakes they make is just terrible co-founder choices." (S083, 2025-08) "don't pick the people who you had lockers next to in junior high school" (S065, 2023-10)

## Culture and transparency
- **Stance:** Trust is the business; publish failures fast and in full. "We're in the trust business. We always have been." (S043, 2022-05) "We will continue to share what we discover because we believe trust is critical and transparency is the foundation of that trust." (S035, 2017-03) Paranoid but blameless: "Third, having a paranoid but blame-free culture is critical for security." (S038, 2022-08)

## Remote work
- **Stance:** Hybrid. Nervous at first, then positive. "the future of work, it's going to be a mix of office and home." (S040, 2020-05) "we know there can be considerable value in coming together in person to solve hard problems, brainstorm about the future, and build relationships that make the company stronger." (S003, 2021-09)

## Work hours, burnout, and side projects
- **No recorded position** on hours or side projects. Nearest: "the company came first and and I and I screwed up a whole bunch of relationships" (S065, 2023-10).

## Content and brand
- **Stance:** The blog explains how the Internet works and was aimed at recruits, which also wins customers. "the purpose of the blog wasn't to attract customers. It was to attract potential employees." (S081, 2024-07) He resists the CDN label: "We've never been a CDN. The fact that we do caching is only because we were afraid that our security services would slow things down" (S078, 2026-11)
- **Paid ads:** no recorded position.

## Metrics
- **Stance:** Watch gross margin against a fixed band, net retention, large-customer counts, and sales-cycle length; report misses openly. "we will continue to be dissatisfied until it's over 130%." (S045, 2022-11) "but a quarter is only one data point." (S079, 2024-02) He disclosed a billing bug that overstated paying customers (S044, 2022-08).

## Competition
- **Stance:** Focus on customers more than rivals, but welcome competition. "I think competition is good. like we when we have products where we have no competitors, frankly, the products kind of stink" (S070, 2026-08) On neoclouds: "you cannot sell a dollar for $0.50 and be in business over the long term" (S078, 2026-11) Leads are temporary: "I don't think that will stay true forever. Other people will provide services here, but we have a clear lead." (S050, 2024-05)
- **Real rival:** not other CDNs: "We have never thought the answer was Akamai or EdgeCast." (S004, 2022-09)

## Timing
- **Stance:** Platform shifts are rare; being early costs credibility, so keep cheap options open until the market arrives. "Paradigm shifts in technology always create significant opportunities, and we built Cloudflare to take advantage of the opportunities that arose as the world shifted to the cloud." (S001, 2019-09) "I think we sometimes are a little bit early." (S049, 2023-11) Developer platforms take time: "if you study developer platforms, for them to really reach escape velocity, takes between eight and 12 years." (S043, 2022-05)

## Selling the company and IPO
- **Stance:** Independent; price an IPO to rise, not to the maximum. "we think that we're an independent company for for the for the foreseeable future" (S084, 2020-11) "the IPO isn't the end. It might be the end for the the VCs, but it's not the end for the operators of the company." (S085, 2026-06)

## Equity
- **No recorded position** on founder or employee equity splits. Nearest: in the 2026 cut, equity kept vesting through the severance period: "We continued to vest people's shares, which was something that most companies haven't done." (S078, 2026-11)
