# Stories: Matthew Prince

Built from the nine batches of notes on 80 sources (2013 to 2026). 20 stories and cases he reuses, most-used first, weighted toward network economics. Each has the lesson he draws and source ids.

1. **Universal SSL given away (2014).** Encryption was the main reason free users upgraded, so making it free was terrifying; the board agreed anyway, the team engineered the cost down first (cheaper ciphers, shared IPs, turning per-certificate cost into a fixed cost), and the encrypted web doubled overnight. Signups rose an order of magnitude and the industry followed. Lesson: engineer a feature's marginal cost toward zero, then give it away; "even if it does hurt revenue in the short term, it's the right thing to do." (S022) Also S002, S023, S024, S063, S081, S083.

2. **Free and pay-as-you-go users who became giant contracts.** An Australian customer free since 2016 signed $17.5 million (S051); a generative AI app free since 2017 became a $1 million deal when Azure Front Door could not take the load (S046); a $200 a month gaming customer became $388,000 (S047); a $60,000 customer renewed at $60 million (S079); a Workers AI customer went from $500,000 to $7 million (S052). Lesson: free users are the "secret sales force": "Behind almost every one of those Fortune 500 wins is a pay-as-you-go customer who advocated for us internally" (S045).

3. **The outage call about planes.** During a bad deploy a transportation customer's CEO called because planes could not land or fuel. Nobody was fired; the fear led to a safe deployment platform that became Workers. Lesson: build products out of your own near-disasters, and treat failures as system failures (S062, S068, S075, S083).

4. **Unspam: $6 million burned.** His first startup, with look-alike high school friends, lost $6 million in 18 months; the founders fought over control. Lesson: failure is survivable if honorable ("we were idiots and we blew it up in every possible way" (S056)), and pick co-founders with opposite skills (S062, S065, S068).

5. **AWS's egregious egress and the Bandwidth Alliance.** He modeled AWS egress as stocks sold against flows bought, found markups far above wholesale, and formed an alliance of clouds that waived transfer fees for mutual customers over private interconnects. AWS "politely declined" (S019). Lesson: when the marginal cost is zero and the fee remains, the fee is lock-in; publish the math and the assumptions (S019, S020, S081).

6. **Unmetered DDoS and the end of FINT.** Cloudflare used to "fail" customers off the network when attacks threatened others; he reviewed the list daily. Once the network was big enough, he made unlimited mitigation official on every plan, including free. Lesson: scale turns a cost into a promise you can afford; never surge-price a customer under attack (S024, S021, S080).

7. **The empty PCI slot and suitcases of GPUs.** Years before AI inference, the team left an empty slot in every server; when demand came they shipped GPU cards, not servers, and staff carried them in suitcases. Lesson: cheap optionality beats buying capacity ahead of demand, and "It takes a lot of atoms to move all the bits that we do" (S005). Also S049, S050.

8. **The NVIDIA press release, reissued.** A 2021 or 2022 announcement of GPUs at the edge got "crickets"; two years later they reissued essentially the same release and the stock doubled. Lesson: timing decides reception; an early flop that buys learning is fine (S049, S075, S085).

9. **The WordPress host at 1,000 times traffic.** A host spends about $3.17 to serve a site it sells for $12.99 (S066; about $2.30 against $12 in S086); at agent-scale traffic the cost passes $2,000 to $3,000 a site. Cloudflare rebuilt WordPress efficiently and open-sourced it. Lesson: ask for the cost curve at 1,000x; flat prices on rising unit costs break (S066, S075, S086).

10. **One agent, a thousand menus.** An agent picking a Manhattan dinner reads 1,000 menus; 999 restaurants pay to serve it and get nothing. Lesson: agents create a tragedy of the commons in which the user does not bear the load cost, so someone must price it (S008, S078, S086).

11. **The registrar born from a near hack.** In 2013 a hacker nearly took Cloudflare's domains through its registrar, so it built its own, then sold it at wholesale with no markup. Lesson: solve your own problem first, then sell it; in a commodity with a known wholesale price, charge wholesale (S027, S056, S083).

12. **Publishers he rolled his eyes at.** Media executives told him AI was killing their traffic; he dismissed them until his team pulled the crawl-to-click data. Lesson: "Just go pull the data" (S056) before you decide. Also S071, S074.

13. **Customers who left the hyperscalers.** A food delivery company moved off AWS for cost and speed (S040); AWS's own team told a gaming company to use Cloudflare (S043); a tech company deep with a hyperscaler signed $130 million over five years after a proof of concept (S080); an AI company chose Cloudflare for $85 million partly for neutrality (S077). Lesson: win the incumbent's customer with a working proof, lower cost, and neutrality, not a discount.

14. **Project Galileo's Ukrainian newspaper.** In 2014 an engineer, following the playbook, cut off a DDoS-hit free site that turned out to be an independent Ukrainian paper that could not pay because banks were offline. Lesson: "It wasn't the engineer's fault." (S015) The playbook was wrong; free protection for at-risk groups followed (S083).

15. **Commodity servers above a nail salon.** Eight people debated specialized hardware versus commodity boxes; commodity won, with every server running every service. Michelle collected spare servers in her Jetta. Lesson: "We were eight people above a nail salon in Palo Alto, and it could have gone either way." (S056) Also S001, S063.

16. **R2 because the CEO said no.** He refused to let the team use public-cloud object stores, so they built one for themselves, then sold it with zero egress; the largest early customer was an AI company storing training data, "the use case we didn't anticipate" (S046). Lesson: products start with an internal need (S081, S046).

17. **Pakistan Telecom and the cricket fan.** Pakistani traffic was being hauled to Frankfurt; a network director who loved cricket, and knew the national team used Cloudflare free, asked for servers in-country. Lesson: serving everyone free creates allies who cut your bandwidth costs (S068, S075).

18. **COVID doubled traffic in two weeks.** On a call with Netflix, Disney, Akamai and YouTube, nobody wanted to cut video quality until Europe's networks forced it. Lesson: capacity is finite; if 2x nearly broke it, 1,000x needs a new architecture (S066, S086).

19. **Bandwidth goes to zero (2009).** Before the company had a name, he and Michelle ran the numbers on compute, storage and bandwidth and saw bandwidth trending to zero cost. Lesson: find the input whose cost is collapsing and build where others still charge for it (S081).

20. **Gmail's impossible free storage.** Gmail's free gigabyte looked like a joke on April 1, 2004, but Google had made storage cheap enough that it was a no-brainer for them. Lesson: what looks too good to be true may be a cost advantage; that is how WARP could be free (S029). Paired with the video market, where vendors billed on bandwidth and so never pushed compression (S026).
