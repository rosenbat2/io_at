---
title: Do negotiated prices tame market power? Evidence from UK bricks (Beckert, Smith & Takahashi, REStud 2026)
date: 2026-12-21
status: ready
paper: Beckert, W., Smith, H., and Takahashi, Y. (2026). Competition in a Spatially-Differentiated Product Market with Negotiated Prices. Review of Economic Studies, accepted and published online June 2026 (volume and issue not seen). DOI 10.1093/restud/rdag064.
link: https://doi.org/10.1093/restud/rdag064
sources_read: the open CEPR Discussion Paper 15379 (first posted October 2020, version 3 of 31 August 2021), main text, conclusion, references and appendices A to C, read as automatically extracted text through an AI helper that returned detailed summaries in several focused passes rather than the raw text, so some table values may be garbled; plus the journal's accepted-paper page for the abstract and bibliographic details. The published REStud article and its online appendix were not read.
summary: In many intermediate-goods markets buyers negotiate prices one project at a time. The authors build and estimate a discrete-choice model of such markets using UK brick transactions, and find that negotiation lowers average markups and merger effects relative to uniform pricing, while making outcomes much more unequal across buyers.
caveats: Every figure comes from the 2021 working-paper version and may differ from the published article, though the published abstract describes the same qualitative findings. The extraction showed small inconsistencies, so numbers are given approximately: the mean transport cost appears as about twenty three point seven in the text and twenty three point nine in a table, a printed log-likelihood for the take-it-or-leave-it model looks like a typo, and the currency symbol was garbled in some extracted tables so I assume pounds sterling throughout, the table labels for the two hypothetical mergers do not obviously match the introduction's description of merging the two largest firms. The model assumes complete information, single-sourcing buyers, independent projects, no capacity constraints and exogenous project location and quantity. Costs and bargaining skill are identified by the model, not observed. The data are one market in 2003 to 2006 and the paper does not test its merger predictions against an actual merger outcome. Remarks about merger review practice and about how this compares with other bargaining models are the hosts' commentary, not results in the paper.
---
# Script for a ~15 minute episode. Numbers only from the CEPR discussion paper 15379, version of August 2021. Style in [brackets]; <short pause> and |backchannels| are Gemini TTS markup.

MAYA [curious, conversational]: Here's a question that merger review quietly depends on. Suppose every buyer in a market negotiates their own price. Is that market more competitive than the concentration numbers suggest, or less?
THEO: My instinct is, it depends who has the bargaining power. |Right.| But go on.
MAYA: Today's paper tries to measure it, in the market for bricks. It's Competition in a Spatially Differentiated Product Market with Negotiated Prices, by Walter Beckert, Howard Smith and Yuya Takahashi. Review of Economic Studies, published online in June twenty twenty six.
THEO: Bricks. Okay. We've done power plants and car tanks. Bricks fit right in.
MAYA: <short pause> A quick note on what I read. The open working paper, the August twenty twenty one version, main text and appendices, through an extraction tool that gave me detailed summaries rather than the raw pages. I did not read the published article. So the numbers are working paper numbers.

THEO: Set the scene. Who buys bricks, and how?
MAYA: The paper looks at facing bricks sold in Britain to the big national house-builders, who buy straight from the manufacturer. Four main manufacturers account for about eighty five percent of sales. Prices are negotiated, they hold for about a year, and they depend on the brick variety, the quantity, and where the project is. Delivery is by hauliers that the manufacturer arranges and charges for separately.
THEO: So there's no list price.
MAYA: Right. And the authors say this describes lots of intermediate goods, construction materials, anything with a few big buyers and a few sellers.
THEO: Why does the pricing format matter for antitrust?
MAYA: Because the policy context is a real merger. The paper discusses a U K Competition Commission inquiry in two thousand seven into a merger between two of the four manufacturers. It reports an H H I around two thousand one hundred, with an increase of about three hundred ninety. Normally that's a red flag. The Commission cleared it anyway.
THEO: And the authors' angle is that the Commission might have been right, for a reason the standard toolkit doesn't capture.
MAYA: That's the motivation. If each buyer negotiates, a seller can't just raise the price across the board when a rival disappears. It's a bilateral fight, project by project.

THEO: What's in the data?
MAYA: Deliveries from the four main manufacturers, two thousand three to two thousand six, aggregated to buyer, variety and destination by year. The final sample is about thirteen thousand eight hundred transactions, from thirty six plants, covering the sixteen largest buyers, which is about ninety four percent of direct delivery volume. They define seventy five products, a bundle of brick characteristics and the plant location.
THEO: Mean price?
MAYA: About a hundred eighty two pounds per thousand bricks, with a standard deviation around twenty five. Transport is substantial. The mean is roughly twenty four pounds per thousand, so about thirteen percent of the price.
THEO: What do they observe and not observe?
MAYA: They see the chosen product and its price. They do not see the products the buyer rejected, or what those would have cost. And they don't see manufacturers' costs directly. They do have external plant level cost data, but only to validate with.
THEO: And the outside option? Buyers could use other bricks.
MAYA: They build an outside good share from housing statistics, roughly new houses minus houses built with the top four manufacturers' bricks. It averages around twenty seven percent. That's a constructed number, so I'd hold it loosely.
THEO: One more descriptive thing. Do buyers just pick the nearest plant?
MAYA: Mostly not. The chosen product is at the nearest plant only about twelve percent of the time, against under three percent if they chose at random. It's among the nearest five plants about forty percent of the time. Distance matters, but it isn't everything.

THEO: Okay. The model. This is where I want the details.
MAYA: Each buyer has projects. For each project it picks one product or the outside good, so single sourcing. Value of a product is a deterministic part, plus a G E V taste shock, so it's a nested logit style setup. Cost has observed shifters, like gas prices and wages, plus a per transaction fixed cost and a normal cost shock.
THEO: And price?
MAYA: Here's the interesting part. Take the buyer's best option, the product with the highest surplus, value minus cost. And take the runner up from a rival manufacturer. The first best seller can't charge more than the surplus gap between those two, because then the buyer switches. And it can't take more than its bargaining share of the gain over the outside good. The markup is the smaller of those two.
THEO: So bargaining skill sets the markup when the rival is weak, and competition caps it when the rival is close.
MAYA: Exactly. And take it or leave it pricing, where the seller makes the offer, is the special case where the seller has all the bargaining power. The authors let the data say how much power the seller really has.
THEO: How do they parameterize skill?
MAYA: A manufacturer effect plus a term in the log of the number of transactions. <short pause> The paper says the model has a non cooperative bargaining foundation, but they flag that the second version, where the disagreement point is buying the other product, has weaker foundations.

THEO [skeptical]: Let me jump to identification. You don't observe the runner up, or its price, or costs. How do you pull bargaining skill apart from cost?
MAYA: That's the crux. Choice and price both depend on the same unobserved shocks, so you can't just regress price on characteristics. It's a selection problem. What they do is write down the joint density of the chosen product and its price, which, with G E V shocks, has a closed form. Then the cost shock is integrated by simulation, two hundred draws per project, and the mean product values are backed out from market shares, the usual B L P style inversion.
THEO: So no instruments.
MAYA: As far as I read, correct. The text doesn't describe any. Transport cost is estimated first, by a regression, then treated as known. And identification comes from the structure. Price covarying with cost shifters tells you about costs. Price against the surplus advantage and the size terms tells you about bargaining.
THEO: That's a lot resting on functional form.
MAYA: It is, and the authors say it. They assume complete information, no search, independence across projects so no capacity constraints and no spillovers between a buyer's projects, and that project location and quantity are exogenous. They also assume one manufacturer's missing transport costs are missing at random.
THEO: Okay. At least it's candid.

THEO: Results. Does the data like the bargaining model?
MAYA: Yes. A likelihood ratio test rejects take it or leave it with a statistic around three hundred fifty five, against a critical value near fourteen. The estimated manufacturer share of the gains averages about fifty four percent, with a range of roughly forty to seventy percent across manufacturer and buyer pairs.
THEO: So sellers get a bit over half of the surplus they create.
MAYA: Where it binds, roughly. And the model passes a check I like. The implied unit cost is about a hundred sixty eight pounds per thousand bricks. External plant level cost data, which weren't used in estimation, say around a hundred sixty eight to a hundred seventy.
THEO: That's close. Though the authors note accounting and economic costs aren't the same thing.
MAYA: They do. Still, it's reassuring. Now markups. The average price cost margin is about eight percent, so low. But the coefficient of variation is about zero point seven four. Lots of dispersion.
THEO: Where does it come from?
MAYA: Partly location. The authors say location explains about a fifth of the standard deviation. And high markup projects tend to be close to the winning manufacturer. They read that as freight absorption. As I'd put it, a plant shades its price for distant buyers to match rivals who are closer to those buyers.
THEO: A familiar spatial pricing story. |Mm-hm.| And substitution?
MAYA: Diversion to the same manufacturer's other products is about forty two percent. That's the portfolio effect, and it matters for mergers, because when two firms combine, that diversion is what they recapture.

THEO: Right, now the counterfactuals, which is what a merger review economist wants.
MAYA: Three exercises. First, force uniform pricing, one price for everyone of a given product at a location. Second, break each manufacturer into single product firms. Third, merge manufacturers.
THEO: Uniform pricing first.
MAYA: The mean markup goes from about fifteen pounds per thousand bricks to about twenty, a rise of roughly a third. The authors split that, about twenty five points of the thirty four coming from moving to take it or leave it, and about nine from moving to uniform pricing on top.
THEO: Hold on. Twenty five and nine.
MAYA: Yes, so most of that increase is the seller getting the full bargaining power. Only the rest is about being unable to tailor the price.
THEO: But not everyone loses.
MAYA: About thirty one percent of projects benefit. In percentage terms, the price change from bargaining to uniform is about minus six and a half percent at the tenth percentile, plus four percent at the median, and plus fourteen percent at the ninetieth. And aggregate buyer welfare falls by roughly eleven percent.
THEO: So negotiation is a mean reducer but it also has losers, who'd be better off under a posted price.
MAYA: Right. Buyers who are far from a plant, or who bargain poorly, can do worse than under a uniform price.
THEO: Hm. The merger part.
MAYA: Merger one, which the paper says matches the pair the Commission reviewed and approved, has a tiny average effect, essentially zero. The second hypothetical merger has a much larger one. The mean markup rises by about three pounds per thousand, roughly twenty percent. The median transaction sees under two pounds, and the ninetieth percentile sees about eight.
THEO: And it's concentrated.
MAYA: Heavily. Manufacturer surplus goes up by roughly twenty percent in that case, with very uneven effects across buyers. The worst affected tenth of transactions takes the brunt of it.
THEO: And the demerger?
MAYA: Breaking multiproduct firms into single product ones lowers mean markups by about twenty five percent, but the top decile of reductions is around thirty times the bottom one. And manufacturer surplus drops about twenty four percent.
THEO: So the story is: low average effects, high dispersion.
MAYA: Yes. And the authors' conclusion is that individualized pricing reduces the average effect of a merger, relative to uniform pricing, but leaves some transactions exposed to larger harm.

THEO [pointedly]: Let me do the referee bit. First problem. The mergers are simulated. Nobody checks that the model predicts what happened after a merger.
MAYA: Right. There's no ex post test. The model is validated on cost, on fit of prices and distance, and on the LR rejection of the simpler model, but not on a merger outcome. So the merger numbers are model predictions.
THEO: Second. Bargaining skill. It's identified from how price co moves with surplus advantage and size. But anything else that moves price with size, like volume discounts or a long term relationship, gets labeled as skill.
MAYA: That's a fair concern, and it's one the paper doesn't resolve as far as I read. They do offer a robustness check with an alternative disagreement point. There the average manufacturer share of gains rises to about eighty one percent, but the mean markup is about fifteen pounds, close to baseline, and the share of projects that gain from uniform pricing drops from thirty one to about twenty two percent.
THEO: So the average markup survives, the details move.
MAYA: Which I'd say is the honest summary. Third, single sourcing and independence across projects. If sellers face capacity limits, or a buyer's projects interact, the story changes. The authors say capacity is probably negligible. I'd want to see it tested.
THEO: And last, it's a specific market and a four year window.
MAYA: Right. The data end in two thousand six.

THEO: Practitioner question. What does an agency economist take from this?
MAYA: Here's my take, not the paper's. The merger simulation toolkit of an average price effect from concentration may be both too high and too low, depending on the buyer. If you analyze a merger with an average, you miss the buyers who'll be hurt most. In a market like this, harm is likely to be concentrated, so you might want to define the group of buyers at risk and look at them separately.
THEO: And I'd add the caution the other way. The headline of low average markups and low merger effects came out of a model. A reviewer who cites it needs the bargaining assumptions to hold in their case. I'd want documents, win and loss data, something to check the bargaining skill estimates against.
MAYA: Agreed. The paper's own policy line is modest. It says individualized pricing should be accounted for in merger policy.
THEO: Connection to the literature?
MAYA: The paper positions itself against the Nash in Nash bargaining models in the Horn and Wolinsky tradition. The difference is that here the buyer picks one seller, so the rejected seller's offer is what caps the price. And on the discrimination side, it extends the oligopoly price discrimination work to individualized prices with buyer bargaining power.
THEO: So negotiation as a form of price discrimination, rather than a separate world.
MAYA: That's roughly how I'd read it.

MAYA [slower, summarizing]: So, the takeaway. In a market where every project has its own negotiated price, concentration measures overstate the average harm from a merger, but they understate how unequally that harm is distributed, and the distribution is what a reviewer needs.
THEO: With the honest limits. One market, one model, and merger predictions that nobody has checked against what actually happened.
MAYA: And working paper numbers, so check the published version before quoting a figure.
THEO: Thanks, Maya. Bricks, it turns out, are a decent window into market power.
MAYA: Thanks, Theo. That's it for this week.
