---
title: Do mergers create efficiencies? Evidence from power plants (Demirer & Karaduman, JPE 2026)
date: 2026-11-30
status: draft
paper: Demirer, M. and Karaduman, Ö. (2026). Do Mergers and Acquisitions Improve Efficiency? Evidence from Power Plants. Journal of Political Economy 134(8), 2262-2312. DOI 10.1086/740222.
link: https://doi.org/10.1086/740222
sources_read: the authors' open version dated June 22, 2025 on Mert Demirer's website (main text, references and online appendix), read in full as automatically extracted text by an AI research helper whose detailed notes the script was written from; plus the abstract and bibliographic details on the journal page. The published article text, its web appendix and the replication package were not read.
summary: Using hourly data on US fossil-fuel generators, the authors find that acquired units become about two percent more fuel efficient on average, about five percent when the direct owner changes and not detectably when only the parent changes. What that says about the efficiency side of the Williamson trade-off, and what it leaves open about prices.
caveats: Estimates come from the June 2025 version and may differ from the published article, whose abstract reports the same headline figures. The pooled all-acquisitions estimate is smaller and often imprecise in several appendix robustness tables. The mapping of controls to columns in the main table was inferred from the extracted text, and one robustness table has headers and notes that disagree. The sample construction counts did not add up in the extracted text. The text describes the manager-qualification comparison group and the number of matched controls inconsistently. Figures were not viewed, only their captions and the surrounding text. The paper estimates no price, markup or consumer welfare effect. Remarks about mean reversion, netting out control trends, portfolio withholding, pass-through and the cost arithmetic are the hosts' commentary, not results in the paper.
---
# Script for a ~20 minute episode. Numbers from the June 2025 author version of Demirer and Karaduman. Style in [brackets]; <short pause> and |backchannels| are Gemini TTS markup.

MAYA [curious, conversational]: Every merger economist has drawn the Williamson picture. A deal raises market power, which is bad, and it might lower costs, which is good. <short pause> We have a large literature on the first half. How much do we actually know about the second?
THEO: Much less. In a lot of merger review, the efficiency is a slide in a deck. Somebody projects synergies, and nobody can check them later.
MAYA: And even when researchers do check, the usual productivity measure is built from revenue. So if prices go up after a merger, measured productivity can go up too.
THEO: |Right.| Market power dressed up as efficiency.
MAYA: Today's paper picks an industry where you can measure efficiency in physical units. It's Do Mergers and Acquisitions Improve Efficiency, Evidence from Power Plants, by Mert Demirer and Ömer Karaduman, in the Journal of Political Economy, August twenty twenty-six.
THEO: And what did you read?
MAYA: The authors' open version from June twenty twenty-five, including the online appendix. Not the published text. The journal's abstract reports the same headline numbers, but details could have changed.
THEO: Good to know. Give me the punchline.
MAYA: Acquired generators become about two percent more fuel efficient on average. When the direct owner changes, it's about five percent. When only the parent company changes, there's no detectable gain.
THEO [skeptical]: Five percent in a mature industry burning fuel in turbines and boilers. I want to know where that comes from before I believe it.

MAYA: Setting first. A fossil-fuel generator turns heat into electricity. The engineering measure is the heat rate, fuel energy in per megawatt hour out. The paper flips it, so the outcome is the log of output per unit of fuel, weekly, by generator.
THEO: So no prices anywhere in the dependent variable.
MAYA: None. That's the design advantage. The product is homogeneous, the input is measured, and input prices or bargaining power don't mechanically move the ratio. And fuel is about seventy-nine percent of operating costs, so this isn't a side metric.
THEO: Is there room to improve? If every plant of a given type runs at the same heat rate, there's nothing to transfer.
MAYA: There's a lot of dispersion. In residual terms, a generator at the ninetieth percentile is about fifty-eight percent more productive than one at the tenth.
THEO: |Oh, wow.| Okay. Data?
MAYA: The core is the E P A's continuous emissions monitoring system, which records hourly generation, heat input and emissions for units above twenty-five megawatts. That's the large majority of fossil capacity. They add ownership data from commercial and federal sources, outage records from the reliability regulator, and plant representatives matched to LinkedIn.
THEO: Over what period?
MAYA: January two thousand to March twenty twenty-three. Five hundred five transactions, about thirty-five hundred generator ownership changes, two hundred forty-four acquiring firms and two hundred twenty-four targets. Roughly four and a half percent of industry capacity changes hands each year.
THEO: And these are reviewed deals?
MAYA: They can face review by the federal energy regulator, the Justice Department and state commissions. The paper notes that most proposed power plant mergers over two decades were approved.
THEO: One distinction you flagged up front. Direct owner versus parent.
MAYA: Yes. In one kind of deal both the immediate subsidiary owner and the parent change. In the other, only the parent changes. The subsidiary typically controls operations and personnel. A parent acts more indirectly, through directors, capital budgets and performance targets, and the paper suggests parent-level deals are more often financial.
THEO: So a built-in contrast between buying control of operations and buying paper.
MAYA: That's the spirit. Though hold on to your doubts, because the two groups aren't identical.

THEO: Strategy.
MAYA: An event study with a never-treated comparison group. There are indicators for the year before the deal and for each of the first three years after, measured relative to earlier periods. Generator fixed effects and week fixed effects. Controls for temperature and humidity, environmental programs and pollution control equipment. Then state-by-month effects, and effects by month for unit characteristics like vintage, fuel, technology and size.
THEO: So a new combined-cycle gas unit is compared against the time path of similar units.
MAYA: That's what those interactions are doing. Standard errors are clustered at the acquisition level. The baseline uses a unit's first acquisition, drops acquired units after three years so they don't become controls, and compares with about twenty-three hundred generators that were never acquired.
THEO: Staggered treatment, though. Two-way fixed effects.
MAYA: They run the Callaway and Sant'Anna estimator as a check and report similar results. As I understand it, that version drops the controls and time trends, and I didn't see its point estimates.
THEO: |Mm-hm.| And the identifying assumption? Nobody acquires a power plant by coin flip.
MAYA: The authors say that almost in those words, that ownership changes are not random. Their argument is about timing. Selection should show up as gradual differential trends, while a new owner creates a break at a known date. They absorb flexible trends, they show flat differences before the deal, and the efficiency path moves a few months after.
THEO: Reverse timing stories? Say the target's veteran plant manager is about to retire, and the buyer knows it.
MAYA: They raise that example. Their check is to look at manager changes with no acquisition, and those show no efficiency gain. They also concede they can't rule out every unobserved factor.
THEO: One more thing to fix in my head. What's the estimand?
MAYA: The average effect on the units that were actually acquired. A footnote is explicit that it doesn't directly tell you what happens under a different antitrust standard.
THEO: Same selection issue we hit in the consumer goods merger episode. The deals you see are the deals that got proposed and cleared.

MAYA: Results. Pooling all acquisition types, in the preferred specification, the year before the deal is about zero. The first year after is point six percent and imprecise. Years two and three are both two percent, with standard errors under one point.
THEO: And with fewer controls?
MAYA: Larger. The simplest specification has nearly four percent in year three. As I read the table, it falls to two once trends by unit characteristics come in.
THEO: So the kind of plant being acquired was already on a different path. Those controls are doing real work.
MAYA: They are. Now split the deals. Where both subsidiary and parent change, about eleven hundred treated units, the effect is one and a half percent in year one, three point nine in year two, and four point nine in year three. Standard errors run from about point seven to one point two.
THEO: And parent only?
MAYA: Minus one percent, minus point three, minus point eight. No gain.
THEO: Any pre-trend there?
MAYA: Funny you ask. The year-before coefficient for parent-only deals is minus point seven with a standard error of point three. So not perfectly flat.
THEO: I'll file that. And dynamics for the direct deals?
MAYA: In the monthly version, pre-deal coefficients are insignificant, divergence starts about five months after the acquisition, reaches around five percent at eighteen months, and then levels off.
THEO: How big is five percent here?
MAYA: The paper reports that within-generator productivity normally grows around point three percent a year. So, my division, that's well over a decade of ordinary improvement.
THEO [impressed]: Arriving in a year and a half.

MAYA: And from here on, the paper focuses on those direct ownership changes. Operations first. Capacity utilization rises one and a half percentage points. The probability of forced outages or reduced output falls about six points, from a base near nineteen percent.
THEO: That's about a third fewer.
MAYA: Yes, though the outage data cover only twenty thirteen to twenty twenty-one. Generation rises about seven percent.
THEO: Precisely?
MAYA: No. The standard error is large enough that the coefficient is only about one point four standard errors from zero. A Poisson version gives about four percent, also imprecise. The text reports the seven percent without much hedging, so I'm adding it.
THEO: And emissions?
MAYA: Carbon intensity falls four point six percent, which mostly mirrors the fuel result, since carbon follows fuel burned. A back-of-envelope in the paper puts the cumulative saving at roughly three hundred sixty million tons of C O two over the sample, assuming gains start at each unit's first acquisition and output is unchanged.
THEO: So it's an accounting exercise, not an estimated equilibrium effect.
MAYA: Right.

MAYA: Now the part I find most interesting, the decomposition. For each generator they estimate a heat rate curve before and after, nonparametrically, as a function of output level, ramping and weather. Before is the three years pre-deal, after is years two and three.
THEO: So the curve says how much fuel you need at any given operating point.
MAYA: Exactly. Then productive efficiency is the shift in the curve, holding the old distribution of operating points fixed. Dynamic efficiency holds the new curve fixed and changes where on it the unit operates, how steadily it runs, how often it swings.
THEO: What's the assumption that buys you that?
MAYA: A Leontief structure between fuel and capital and labor, and a residual that's a shock realized after operating choices, so it's uncorrelated with output and ramping.
THEO: That rules out a manager seeing a problem in real time and backing off the load.
MAYA: That would be the concern, yes. Under the assumption, productive efficiency is three point nine percent, with an interval from two point nine to four point eight. The curve moves down at all load levels, more near full capacity. Dynamic efficiency is one point seven percent, with an interval from zero to four point two.
THEO: Those add to five point six, more than the total.
MAYA: They describe them as about three quarters and about thirty percent, and a footnote attributes the mismatch to estimation noise. The abstract rounds to three quarters productive and the rest dynamic.
THEO [sharper]: Let me press on this. Is the three point nine net of what happens to control plants?
MAYA: Not in the formula, which averages over acquired generators only. They do construct curves for matched never-acquired units, and describe those as stable, with a slight shift consistent with ordinary productivity growth.
THEO: So as commentary, I'd want the differenced number. The comparison spans several years. At point three percent a year, drift alone could be something like a point.
MAYA: That's a fair request. It wouldn't erase the effect, but it would be cleaner.
THEO: And the dynamic piece?
MAYA: There's direct evidence of steadier operation. Variation in both heat rate and utilization falls, and big ramps, swings between very low and very high output within a few days, drop about twelve percent. But the authors say they can't separate why. It could be lower heat rates changing dispatch, fewer outages, or coordinated bidding across a portfolio.
THEO: And that last one is exactly where an antitrust economist sits up. Portfolio bidding can be better optimization, or it can be strategy.
MAYA: The paper counts portfolio effects inside dynamic efficiency. Hold that, we'll come back to prices.

THEO: First, how do owners do it? New turbines?
MAYA: Apparently not. For a subset of larger utilities with annual cost data, there's no increase in capital expenditure. The year-three coefficient is about minus point two four in logs, imprecise, and they can reject increases above five percent at the ten percent level.
THEO: That's under two hundred treated units, though.
MAYA: Yes, and the authors urge caution. Non-fuel costs show nothing precise. Employment dips in the first year and is back to about zero by the third, but there's a negative coefficient before the deal as well.
THEO: Maintenance?
MAYA: The probability of maintenance falls by about five points from a base under ten percent.
THEO: Hm. Half as much maintenance. That could be a better run plant, or it could be deferred maintenance that bites in year six.
MAYA: The authors themselves flag that efficiency gains could come with wear and tear beyond three years. They report five-year estimates, and for direct ownership changes the year-five effect is still four and a half percent.
THEO: Some reassurance. Not proof about the equipment's life.
MAYA: Agreed. So what changes? People. The introduction says fifty-five percent of acquired plants change managers within a year. Incoming managers are somewhat more educated, about five and a half points more likely to hold a master's degree.
THEO: Relative to whom?
MAYA: The text describes the comparison group two different ways, so I'd keep it loose.
THEO: And is the manager the mechanism?
MAYA: Here the evidence is mixed. Manager changes without acquisitions do nothing. And deals with and without a manager change show gains of similar size, a bit over five percent each.
THEO [laughing]: So the gain doesn't need a new manager, and a new manager alone doesn't deliver it.
MAYA: The authors call these results inconclusive on their own. The reading is that it's operational know-how from the acquiring organization, not capital.

THEO: Does the buyer actually have know-how to transfer?
MAYA: They compare productivity levels for deals where both firms keep other plants. Acquirers' plants are one point seven percent more productive than targets'. The plants being sold are three percent below the target's other plants. After the deal, the sold plants improve by about five percent and land at the acquirer's level.
THEO: Three plus one point seven is about five. So they converge to the new parent.
MAYA: That's the pattern. High productivity firms buy underperforming assets from low productivity firms. The acquirer's and target's other plants don't move much.
THEO: Now my mean reversion question. If firms sell a plant because it just had a bad stretch, it'll recover under anyone.
MAYA: A permanently weak plant is absorbed by the fixed effect, so the worry is a temporary dip. The year-before coefficient is near zero, which cuts against a dip right before the sale. I didn't see mean reversion discussed explicitly.
THEO: And recovery wouldn't obviously explain why only direct ownership changes get it.
MAYA: Unless the two deal types select different plants.
THEO: Which you hinted at.
MAYA: Parent-only units are older on average, installed around nineteen eighty-four versus nineteen ninety-five, less likely to be gas, sixty-eight percent versus eighty-nine, and come in much bigger deals, around fifteen units against five.
THEO: So as a test of operational control, the contrast is suggestive. It isn't a randomized comparison.

MAYA: Heterogeneity. By the third year, effects are larger for serial acquirers, by almost six points, and for above-median size acquirers, by about four. Bigger generators gain a bit more. Age does nothing. And deals where the buyer had no capacity in that local control area gain about four points less.
THEO: Do those survive together?
MAYA: When all the interactions go into one regression, in the appendix, serial acquirer and cross-market stay significant. Firm size flips sign and loses significance. The authors say none of this is causal.
THEO: Cross-market is the interesting one. Buyers already present in the area get larger gains. Those are also the deals where I'd worry about market power. Both sides of Williamson may be bigger in the same transactions.
MAYA: That's your inference, and I think it's a good one. A control area isn't necessarily the antitrust market, though.

THEO: Robustness. Where does it bend?
MAYA: Looking at year three, direct changes hold up well. Matching to never-acquired units in other regional markets gives four point seven. Weighting by capacity, five. Using net generation, three point three. Including repeat acquisitions, three point three. Only post twenty ten deals, three point seven. And a placebo using minority stake purchases shows nothing.
THEO: And the pooled two percent?
MAYA: Weaker. Including repeat deals, one point one. Capacity weighted, one and a half. After twenty ten, one. Net generation, point eight. None of those four clears the five percent level, by my reading of the standard errors.
THEO: So the headline in the abstract, two percent on average, is the fragile one. The sturdy claim is the conditional one about direct control.
MAYA: That's my reading of the tables. The text calls the repeat-deal and net generation effects slightly smaller, and I didn't see it discuss the lost precision.
THEO: And I'd note that the sturdy claim is on a subsample. It has a sensible rationale, but all the mechanism work is conditional on the group where the effect shows up.

THEO [leaning in]: Now prices. Do consumers get any of this?
MAYA: The paper doesn't estimate it. No prices, no markups, no consumer welfare. The introduction says it identifies one component of the merger welfare analysis. It also cites MacKay and Mercadal, who find wholesale prices rose even as generation costs fell.
THEO: Do they address withholding?
MAYA: Indirectly. Output at acquired units rises, which they read as a sign acquirers aren't withholding those units. They also say that with inelastic short-run demand, the extra output mostly displaces other generators. And they note national concentration stayed broadly stable despite all the deals.
THEO: Two pushbacks, both commentary. Withholding is a portfolio strategy. You can run the plant you bought harder and hold back a different one, and unit-level output won't tell you. Utilization does rise, but the generation estimate itself was imprecise.
MAYA: And the second?
THEO: National concentration isn't the relevant statistic in electricity. Transmission constraints make markets local and hour specific.
MAYA: I'd agree with both. The paper isn't a conduct study.
THEO: There's also incidence. In a uniform price auction, if a cheaper unit isn't setting the price, the cost saving mainly goes to its owner. That's still a real resource saving, but a consumer standard weighs it differently.
MAYA: Right, total welfare and consumer welfare can come apart here.

MAYA: Where does it sit? In U S manufacturing, Blonigen and Pierce find mergers raise market power with no productivity effect. In ready-mix concrete, Kulick finds a six percent productivity gain, yet prices still rose. And in early Japanese cotton spinning, Braguinsky and coauthors find acquirers weren't more productive when operating, but were more profitable through better inventory management and capacity utilization, and raised utilization at the plants they bought.
THEO: So the answer to whether mergers create efficiencies has been, it depends, with unusually good physical measurement here.
MAYA: And the authors say much the same. Their conclusion is a mixed view. Mergers can produce large efficiencies, possibly merger specific, but parent-only changes show none on average, so you need analysis tailored to the deal.
THEO: What about merger specificity?
MAYA: Their argument is that capital upgrades could be financed without a merger, say through new capital or a minority investor, while transferring operating knowledge is harder to get that way. Since they find no capital increase, they lean toward merger specific.
THEO: With the caveat that contracts for operating services exist. I'd want to know whether a management agreement could do the same job.
MAYA: The paper says it can't say why prior owners didn't make these improvements themselves.

THEO: So what does an agency economist do on Monday?
MAYA: My suggestions. First, this kind of efficiency is verifiable with operating data, before and after, so ask parties for the specific channel. Heat rate curves, outages, ramping. Second, ask whether the buyer takes operating control. Third, look at the acquirer's own fleet performance against the target's.
THEO: And don't borrow five percent as a presumption.
MAYA: Definitely not. Though for scale, my arithmetic, about five percent better fuel efficiency with fuel near four fifths of operating cost is something like a four percent cut in operating cost.
THEO: Which in a pricing pressure calculation is not a trivial credit. It could offset modest upward pressure and do little against a large one.
MAYA: For power markets you'd model the bidding directly, but yes, that's the order of magnitude.
THEO: My list for a follow-up paper: net the decomposition against controls, estimate prices for the same transactions, and look at maintenance and reliability past five years.

MAYA [warm]: One line. When the new owner actually takes over operations, acquired power plants burn noticeably less fuel per unit of output, apparently without major new investment.
THEO: And the caveat I'd attach: that's the efficiency side of the trade-off only, on the deals that happened, with the pooled average much shakier than the direct-control estimate.
MAYA: Agreed. <short pause> That's it for this one.
