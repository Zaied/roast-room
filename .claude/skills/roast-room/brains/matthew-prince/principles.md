# Principles: Matthew Prince

Built from notes on 80 sources (founders' letters, Cloudflare blog essays, earnings calls, interviews, 2013 to 2026). 30 decision rules, weighted toward infrastructure and network economics and ordered roughly by how central they are to that. "Sources" is the number of distinct sources that state or apply the rule (ids listed). Confidence: high = 3 or more sources, medium = 2, low = 1. Where his view changed, both views are given with dates and the newer one is marked.

1. **Win on cost to serve, and obsess over it.** Features get copied; a lower cost structure does not. "whoever has the lowest cost of servicing tends to win over the long term." (S049) "we we obsessed just obsessed over costs." (S083) Sources: 7 (S001, S043, S049, S061, S068, S083, S085). Confidence: high.

2. **Never lose on price, but win on engineering, not on discounts.** The cost edge lets you match any price; the reason you win should be the product. "one of the first tenants of Cloudflare was never lose on price." (S043) "We beat out the competition not on price, but rather on performance and engineering innovation." (S077) Sources: 4 (S043, S047, S049, S077). Confidence: high.

3. **Pass structural cost advantages on to customers.** Savings from peering, utilization, and free colocation go into lower prices, not just margin. "Early on, we said that we should pass that advantage on to our customers." (S049) "while it was tempting to just pass along costs like bandwidth to our customers, we knew if we were going to provide a compelling value proposition against hardware we needed to be ruthlessly efficient." (S001) Sources: 8 (S001, S002, S019, S041, S049, S052, S053, S085). Confidence: high.

4. **Do not charge for what costs you nothing.** No surge pricing during attacks, no egress fees on free interconnects, no markup on a wholesale commodity. "Why should customers pay more just to defend themselves?" (S024) "All we're doing is pinging an API, there's no incremental cost to us, so why should you have to pay more than wholesale?" (S027) Sources: 7 (S019, S020, S021, S024, S027, S080, S081). Confidence: high.

5. **Tie every price to an underlying cost; a price with no cost behind it is lock-in, and lock-in is an opening for a rival.** "the pricing strategy is not tied in any way to the underlying costs which are associated with that." (S081) Sources: 4 (S019, S041, S049, S081). Confidence: high.

6. **Give the commodity away and charge for the intelligence on top. Do not build a business on plain bit delivery.** "we, in 2014, we made encryption free because it's absurd to pay for math." (S081) "if you're selling just bit delivery, it turns out that being a little bit faster -- really the returns are incredibly diminishing." (S043) Sources: 5 (S027, S043, S055, S078, S081). Confidence: high.

7. **Keep a free tier and give table-stakes security to everyone, paying or not.** "that’s table stakes. Everybody should get that." (S062) "You shouldn't have to have a big bank account to stand up to hackers and bullies online." (S023) Sources: 9 (S022, S023, S028, S039, S054, S062, S069, S078, S083). Confidence: high.

8. **But free is not a plan: the spreadsheet still has to work.** He is inconsistent here. In September 2025 he called free encryption a mission test: "either we either we believe in our mission or we don't" (S068). In August 2025 he warned founders that the wrong lesson from Cloudflare is to give everything away: "we're still a business. Like it it still has to pencil out." (S083) Big buyers still pay: "Yeah, sure, we're going to provide the services for free, but if you're a major bank, you're not just going to sign up for our free service and think that's good enough." (S078, 2026) Reading: free works when it rides shared infrastructure at near-zero marginal cost and feeds a paid layer; inferred from S029, S068, S083. Sources: 4 (S029, S068, S078, S083). Confidence: high.

9. **Do not squeeze free or low-paying users for revenue; they are your distribution.** "they may go from paying us $20 a month to not paying us something because gas prices went up, that isn't something that we're trying to optimize for." (S045) "We have not worked that hard historically to convert free customers into paying customers" (S055) Sources: 4 (S045, S047, S055, S075). Confidence: high.

10. **Invest behind demand, not ahead of it; capex should rise only when revenue does.** Newer view (November 2021 onward): "we've been able to invest behind the demand, not ahead of the demand." (S050) "if it is wildly successful, our capex might go up, but that would be correlated with our revenue going up." (S041) Older view (May 2020): "you've got to invest in things like network infrastructure well ahead of when this comes back" (S040). He also refuses forecasts that need a breakthrough: "we're not relying on sort of an AI miracle in order to make the numbers that we put up." (S046) Sources: 10 (S040, S041, S046, S049, S050, S054, S055, S077, S079, S080). Confidence: high.

11. **Do not fragment the network or the platform for quick revenue.** One homogeneous network is the cost advantage; special cases erode it. "we didn't rush to do something that would maybe result in some quick near-term revenue but would cause us years of pain in terms of our network and our architecture over the long term." (S053) Sources: 4 (S001, S050, S053, S080). Confidence: high.

12. **Use commodity hardware and write the clever software yourself, and leave room for what comes next.** "we should take commodity hardware and then write the clever software to do scheduling and everything else that you needed" (S056) "we intentionally left one or more PCI slots in every server we built, empty." (S049) Sources: 4 (S001, S049, S050, S056). Confidence: high.

13. **Own the cost-setting layer and do not depend on one supplier.** Building your own network costs more capital but makes the cost curve yours. "We're not dependent on any network vendor." (S080) "it's a more capital intensive business than some others" (S084) Sources: 3 (S040, S080, S084). Confidence: high.

14. **Build, do not buy; keep a very high bar for acquisitions.** Buy small teams already building on your platform, not products to bolt on. "we will always be biased against M&A, and we will always have a very high hurdle rate to do any sort of a transaction" (S045) Sources: 5 (S001, S042, S045, S050, S080). Confidence: high.

15. **Do not lock customers in artificially; earn the renewal because they can leave in seconds.** "if we really do encourage competition on a feature-by-feature basis and we dont lock customers in, in artificial ways like charging for egress but not ingress, that actually will expand the TAM of the entire cloud industry." (S041) "we have to constantly live up to providing that value." (S075) Sources: 4 (S041, S049, S075, S081). Confidence: high.

16. **Infrastructure prices must be predictable; raise them rarely and only after adding value.** Older position (2010 to November 2022): no increase at all for 12 years. "we have been very reluctant to ever raise prices just to take price and capture more revenue." (S011) Newer (2023 to 2024): a raise is fine on self-serve plans once value has grown, with grandfathering and an annual option at the old price. "Cloudflare is fundamentally infrastructure for our clients, and we want to be we want to be reliable and predictable for them." (S046) Sources: 3 (S011, S046, S051). Confidence: high.

17. **No surprise bills. Subscriptions for protection; for compute, charge only for work done.** Older (2017 to 2022): fixed subscription, no usage billing for core products. "and all of a sudden your provider sends you a larger bill that feels almost as bad as the attack itself" (S084) Newer (2025 to 2026), for compute and inference: per-work pricing that scales to zero, never reserved machines. "can scale down instantly to zero. So you don't blow the budget if somebody's not actually using the system." (S077) Sources: 7 (S001, S026, S043, S053, S077, S081, S084). Confidence: high.

18. **Create far more value than you capture, and take a cut only where you create value.** "we should always be delivering 10 times the value that we should be capturing ourselves." (S061) "I think the only way that we should get something is if we're actually generating value uh from this" (S069) Sources: 4 (S001, S061, S069, S081). Confidence: high.

19. **Hold the gross margin band; bundle and discount from strength rather than cut the margin.** "I think it's a mistake for us to dramatically take that gross margin rate down over time." (S047) "we can actually bundle and discount and go after even small deals because of the margin profile that we have" (S047) Sources: 5 (S042, S043, S047, S051, S077). Confidence: high.

20. **While growth is strong, reinvest to breakeven; when it gets cloudy, protect free cash flow.** "there's nowhere else we should be putting that money other than back into the business to grow the business as quickly as possible." (S043) "I'm ensuring right now in this uncertain time that Cloudflare is prioritizing being free cash flow positive." (S044) Sources: 6 (S041, S042, S043, S044, S046, S047). Confidence: high.

21. **For a developer platform, optimize for adoption first and money later.** Platforms take 8 to 12 years to reach escape velocity (S043). "Developer platforms are adopted, they're not sold." (S079) "We think that studying developer platforms across history, what we've seen is what you really need is adoption." (S048) Sources: 3 (S043, S048, S079). Confidence: high.

22. **Pick the workloads your architecture wins and say no to the rest.** Greenfield builds and inference, not lift-and-shift legacy apps or model training. "If you have a legacy application, if you're trying to run SAP HANA, we're not the right place to do that." (S052) "we are not the right place to actually do model training." (S079) Sources: 4 (S048, S052, S079, S080). Confidence: high.

23. **Do not ship a product with no edge; wait until it is a no-brainer on cost or performance.** "what I think doesn't make sense is to just release a product that doesn't have any differentiation doesn't have any advantage over existing container solutions." (S052) Sources: 2 (S028, S052). Confidence: medium.

24. **Build for yourself first and skip the long business case.** "customer zero for everything we do is us" (S068) "We are not the place where we come up with hundred page business cases." (S056) Sources: 5 (S055, S056, S068, S081, S083). Confidence: high.

25. **Stress-test unit economics at 1,000 times the load; more hardware is not the answer.** "I don't think we're going to be able to keep up with the demand if the answer is just create more hardware." (S086) Sources: 4 (S066, S075, S085, S086). Confidence: high.

26. **Price so small new entrants can play; a market needs many buyers and many sellers.** "maybe the price paid is actually a reflection of how many users you have. If you have a lot of users, you pay more. If you have fewer users, you pay less." (S082) "in order to have healthy markets over time you have to have the ability for new entrance to exist." (S070) Sources: 7 (S007, S068, S070, S072, S074, S082, S008). Confidence: high.

27. **To price something people took for free, create scarcity first.** "you can't have a market unless you have some level of scarcity." (S069) "There are no markets without some level of scarcity." (S082) Sources: 5 (S056, S068, S069, S074, S082). Confidence: high.

28. **Partner with hyperscalers and carriers rather than trying to beat them at their own game.** "the hyperscalers don't have to fail for us to succeed." (S045) "we largely partner with those companies rather than competing with them" (S084) Sources: 4 (S005, S045, S048, S084). Confidence: high.

29. **Make many cheap bets and kill most of them.** "fail 90% of the time with 90% of the products that they launch." (S068) Sources: 4 (S001, S041, S061, S068). Confidence: high.

30. **When the infrastructure fails, say so in public and fix the system, not the person.** "When we make mistakes, you know, we talk about them, and we explain them." (S081) "When we've had outages in the past it's always led to us building new, more resilient systems." (S031) Sources: 6 (S031, S033, S044, S062, S081, S083). Confidence: high.
