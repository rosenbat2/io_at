---
title: Can a quality rule raise prices and still help consumers? Chile's generic drugs (Atal, Cuesta & Sæthre, REStud 2026)
date: 2026-12-28
status: ready
paper: Atal, J. P., Cuesta, J. I., and Sæthre, M. (2026). Quality Regulation and Competition: Evidence from Pharmaceutical Markets. Review of Economic Studies, advance article published October 2026 (volume and issue not seen). DOI 10.1093/restud/rdag113.
link: https://doi.org/10.1093/restud/rdag113
sources_read: the open NBER Working Paper 30325 (first posted August 2022, revised January 2025), read as automatically extracted text through an AI helper that returned detailed summaries in several focused passes rather than the raw text: the introduction, setting and data, the reduced-form results, the consumer survey, the model and estimates, the equilibrium and welfare results, the counterfactuals, the conclusion, and the adverse-events table in Appendix A. Some of the appendices and the references were not seen, and the helper's summaries of the two versions' layouts were not always consistent about which version a passage came from. Also read the journal's own page for the abstract and the advance-article record. The published REStud article was not read.
summary: Chile required generic drugs to prove bioequivalence, and the number of drugs on the market fell by roughly a fifth while average prices rose by about thirteen percent. The authors build and estimate a model of entry, certification and demand, and find that the rule improved welfare anyway, mainly because it resolved consumers' doubts about generic quality.
caveats: Every figure comes from the January 2025 working-paper revision and may differ from the published article; the journal page's abstract reports an eighteen percent fall in the number of drugs where the working paper says about twenty or twenty one percent, so the published estimates may have moved. Small inconsistencies in the extracted text are handled with approximate wording, for example the fall in drug counts in small markets appears as thirty percent in the abstract and thirty four percent in the text. The reduced-form design relies on the timing of deadlines being unrelated to market trends, which the authors say they cannot test directly. Product quality is inferred by the model, not observed, and the split between information and consumer aversion depends on model assumptions. Welfare results depend on two assumptions about how to treat aversion to generics and on normalizations for non-bioequivalent drugs. The paper does not measure health outcomes and finds no clear change in adverse events or recalls. Remarks about merger review and antitrust practice are the hosts' commentary, not results in the paper.
---
# Script for a ~15 minute episode. Numbers only from NBER Working Paper 30325, January 2025 revision. Style in [brackets]; <short pause> and |backchannels| are Gemini TTS markup.

MAYA [curious, conversational]: Here's a puzzle for a competition economist. A government tightens a quality rule. Afterward, there are roughly a fifth fewer products on the market, and average prices are up about thirteen percent. On the usual antitrust scorecard, that looks like a disaster. Did the rule hurt consumers?
THEO: On the scorecard, yes. But you wouldn't be telling me this if the answer were that simple.
MAYA: <short pause> Today's paper is Quality Regulation and Competition: Evidence from Pharmaceutical Markets, by Juan Pablo Atal, José Ignacio Cuesta and Morten Sæthre. It's forthcoming in the Review of Economic Studies, and it's about generic drugs in Chile.
THEO: Okay, a regulation paper. We haven't done one of those yet.
MAYA: A quick note on what I read. The open NBER working paper, the January twenty twenty five revision, through an extraction tool that gave me detailed summaries rather than raw pages. I did not read the published article. In fact the journal's abstract says the drop in drugs is eighteen percent, where the working paper says about twenty one, so treat every number as working paper vintage.

THEO: Set the scene. What's the policy?
MAYA: Chile's retail drug market. About eighty percent of purchases are fully out of pocket, there's no price regulation, and advertising directly to consumers is banned. Three chains hold more than eighty percent of the market.
THEO: Concentrated retail, no price controls.
MAYA: Right. And the policy is a bioequivalence requirement for generics. A generic has to show it behaves like the original in the body. The first list of molecules came in two thousand five, testing norms in two thousand nine, and by March twenty eighteen the rule covered a hundred sixty seven molecules.
THEO: How was it enforced?
MAYA: At licence renewal, which happens every five years. A drug without bioequivalence approval simply loses its licence. And the deadlines kept getting extended, because uptake was slow and testing capacity was short. The paper counts nine distinct combinations of dates across groups of molecules.
THEO: And that's the variation.
MAYA: Exactly. Hold that thought. Two more facts. Testing costs a manufacturer somewhere between about forty eight thousand and two hundred forty thousand dollars per drug. And the median drug had only about ninety nine thousand dollars of annual retail revenue in two thousand ten. So for a lot of small products, that cost is not trivial.
THEO: Lots of drugs, thin margins. |Mm-hm.| What do the segments look like?
MAYA: Three. Innovator drugs, branded generics, which I'd describe as copies sold under a brand name, and unbranded generics sold under the molecule name. Unbranded ones are several times cheaper than branded generics, and something like seven to ten times cheaper than the innovator. In two thousand ten, branded generics had about forty one percent of sales, innovators thirty four, unbranded twenty five.
THEO: So people pay a big premium for the brand name, even for a copy.
MAYA: Which is the puzzle at the heart of the paper. Why? Is it that consumers don't trust unbranded copies?

THEO: What's the data?
MAYA: Monthly prices and sales from IQVIA, from January twenty ten through December twenty seventeen, matched to the regulator's registry of licences and bioequivalence certifications. Markets are defined by molecule. The final sample is about a hundred fifteen markets, roughly seventeen hundred eighty drugs, and about a hundred one manufacturers.
THEO: And the bioequivalence share grows fast.
MAYA: From essentially nothing, about three hundredths of a percent market share in twenty ten, to about thirty percent by twenty seventeen. By then, branded generics are at about forty five percent of sales and unbranded at about thirty eight, and the innovator's share has fallen.

THEO [skeptical]: Okay. Empirical strategy. Staggered rollout. What has to be true?
MAYA: It's a difference in differences with differential timing. Treatment in a market is the share of its generics whose licence renewal has passed the relevant deadline. They use the modern estimators, doubly robust, Callaway and Sant'Anna style, with a window of twenty four months on each side. Counts are modeled with Poisson, with market and month fixed effects, and standard errors clustered by market.
THEO: And the identifying assumption is...
MAYA: That nothing market specific drove when the decrees and deadlines landed. The authors say plainly that they can't test that directly. Their argument is that extensions were driven mainly by testing capacity, that market observables don't line up with timing, and that pre-deadline trends look well behaved. In the text I read, though, they don't report pre-trend coefficients.
THEO: I'd like to see those. But renewal dates are a nice source of variation, because they're set by when the drug was licensed, not by market conditions.
MAYA: Arguably exogenous, yes. That's the authors' case.

THEO: Results.
MAYA: Three headline effects. One, the number of drugs falls by roughly twenty percent. It's driven by exit of generics that lacked bioequivalence, branded and unbranded. Innovator counts don't change.
THEO: And the big one, prices.
MAYA: Average paid prices rise about thirteen percent, mostly from unbranded generics. Innovator and branded generic prices show no significant change.
THEO: Total sales?
MAYA: No significant change. The bioequivalent share goes up, the non bioequivalent share goes down.
THEO: Where's the heterogeneity?
MAYA: Market size. In markets below median revenue, drugs fall by somewhere around thirty percent and prices rise about twenty six percent. In large markets, drugs fall about thirteen percent and there's no significant price effect.
THEO: Small markets, high certification cost relative to revenue. That's what you'd expect.
MAYA: And on why prices rose, the paper decomposes it. More than half, by one reading about two thirds, comes from incumbents raising prices. The rest comes from entry of pricier drugs.
THEO: Which is the thing an antitrust economist sees: exit, then price increases by the survivors.
MAYA: Exactly. If we stopped here, this is a story about a rule that thinned out competition.

THEO: So what's the rest of the paper doing?
MAYA: It asks why sales didn't fall. If consumers were just paying more for the same stuff, you'd expect quantity to drop. They didn't. So the authors go and measure perceived quality. They survey about four hundred one frequent buyers recruited outside pharmacies, mostly about atorvastatin.
THEO: One molecule, then.
MAYA: One molecule, yes, which they flag. Consumers rate the innovator above every generic, branded generics above unbranded, and bioequivalent drugs above non bioequivalent ones. The bioequivalence premium closes the gap between branded and unbranded, but not the gap to the innovator.
THEO: So certification does something to beliefs.
MAYA: That's the hypothesis, and then they need a model to quantify it.

THEO: Model. Walk me through it, quickly.
MAYA: Demand is a nested logit where consumers spend a fixed share of income on the molecule. The value of a generic is the innovator's value times its expected quality, minus an aversion to generics. Supply is a two stage game. In stage one, potential entrants decide whether to enter, knowing their own quality draw, bioequivalent or not, but not rivals'. That's an incomplete information entry game. After the regulation, generics also pay a certification cost, and bad drugs are barred. In stage two, entrants set prices, Bertrand.
THEO: The Seim style entry game.
MAYA: Yes, and for estimation they back out entry probabilities directly from the data, in the spirit of Sweeting, to dodge multiple equilibria.
THEO: Now the crux. Information versus aversion. If a consumer discounts unbranded generics, is she wrong about quality, or does she just dislike them? How do you tell?
MAYA: That's the hard part. They use the supply side. After the rule, which drugs exit tells you the quality distribution. High quality drugs are more profitable, so exit differences between high and low profit drugs pin down how many were bad. That's the quality share. And once you know actual quality shares, whatever perceived discount remains is aversion, not information.
THEO: So it leans on the model.
MAYA: Heavily. Demand instruments are Norwegian prices for the same drug class, the share of presentations past their renewal deadline, and the average age of competing drugs.
THEO: I'd note quality isn't observed anywhere. It's inferred.
MAYA: Right, and the authors say so.

THEO: What do the estimates say?
MAYA: Own price elasticities average about two point four for innovators, four point six for branded generics, and four point nine for unbranded. Markups are about twenty one to twenty two percent for generics, and forty four for innovators. The share of bioequivalent drugs before the rule is about ninety seven percent for branded generics, but only about sixty nine for unbranded. So the rule bites on roughly thirty one percent of unbranded generics, and three percent of branded ones.
THEO: And certification costs?
MAYA: About a hundred eighty three thousand dollars for drugs made in developing countries, and essentially zero for developed country manufacturers. Before the rule, about forty seven percent of generics earned less than the annualized certification cost.
THEO: So a lot of exit was mechanical.
MAYA: Partly, yes. Entry itself is not cheap either. The average entry cost is about three hundred fifty thousand dollars, and branded generics pay roughly thirty percent more than unbranded ones. And the key decomposition: roughly eighty percent of the rise in unbranded generics' relative perceived value is resolved information, and the rest is reduced aversion.
THEO: Wait, say that again.
MAYA: Most of the demand boost comes from consumers learning that a certified generic really is good.
THEO: And what does that do on the supply side?
MAYA: Here's a nice exercise. Turn on only the information channel, and the average market gets about four tenths of an unbranded firm more, roughly seven percent, with almost no change in unbranded prices. So the information effect alone is pro competitive.
THEO: Interesting. The exit comes from the other pieces.
MAYA: Exactly. The aversion change on its own trims branded generic firms by about six percent and unbranded ones by about nineteen. The standard and the paperwork do the rest.

THEO: Now welfare. Does the thing pass the test?
MAYA: Annual welfare rises by roughly forty to seventy eight million dollars, which is about three point seven to six point one percent. Consumer gains do most of that work, roughly four to seven percent in compensating variation. And the range comes from the paper's two assumptions about how to treat residual aversion. Under one, whatever aversion remains after the reform is treated as real; under the other, none of it counts as welfare relevant.
THEO: What's on the cost side of the ledger?
MAYA: Producers don't lose much. Variable profits fall by under a million dollars a year, certification costs run to about nine point seven million, and lower entry saves about five point six million in fixed costs. So the certification bill is the visible cost.
THEO: Winners and losers?
MAYA: Welfare falls in about a quarter of markets. Forty eight percent of below median markets, versus about two percent of larger ones.
THEO: So small markets lose.
MAYA: Where certification costs weigh on thin products, yes. And the equilibrium decomposition shows it. The quality standard alone cuts branded generics by about three and a half percent and unbranded by about twenty. Adding certification costs pushes those to roughly thirteen and twenty six, and unbranded prices rise about twenty three percent.
THEO: So the standard and the paperwork are different things.
MAYA: Right. The total drop in drugs is about forty six percent larger because of certification costs.

THEO: And counterfactuals. Is there a better design?
MAYA: Two. First, subsidize certification. Without it, firm counts fall roughly thirty percent in small markets and fourteen in large ones. A full subsidy cuts those declines by about fourteen points and two and a half points. Second, replace the standard with disclosure, keep everything on the shelf but label quality.
THEO: And?
MAYA: Almost no exit among unbranded generics, less than one percent. Consumer welfare is slightly higher than under the standard. But total welfare is lower, about three point one versus three point seven percent, since the low quality drugs stay on the shelf.
THEO: So standards beat labels, but only narrowly.

THEO [pointedly]: Referee time. First. Welfare depends on how you value the non bioequivalent drugs that left. The authors normalize that, and they say conclusions depend on it, though gains stay positive across the range they test.
MAYA: Second, health. The paper does not measure health outcomes. In the appendix, hospital admissions, hospital days, and recalls show no clear change. But those estimates aren't distinguishable from zero, so I'd read that as no evidence, not evidence of no effect.
THEO: Third, quality is exogenous. Firms can't respond by investing in better drugs.
MAYA: Which the authors flag. And they note that the policy may have enabled more aggressive generic substitution rules, which isn't in the model.
THEO: And the one I'd press on: sorting the information channel from aversion. If eighty percent rides on how the supply side identifies quality, any misspecification there moves the headline.
MAYA: Agreed. That's the piece I'd most like a robustness table for.

THEO: Practitioner view. What should an antitrust economist take away?
MAYA: Here's my take, not the paper's. Fewer firms and higher prices after a regulation isn't, by itself, evidence of harm. If the rule changes what consumers believe about quality, demand shifts, and the scorecard misleads.
THEO: But I'd also say the opposite. The paper shows a regulation acts as an entry barrier, and the barrier falls hardest on small markets. If I were a competition agency, I'd ask whether the compliance cost is the minimum needed to deliver the information.
MAYA: That's what the subsidy counterfactual speaks to. In the authors' conclusion, the standard works best where baseline quality is low, and certification subsidies help especially in small markets.
THEO: Connection to the neighbors?
MAYA: It sits between the minimum quality standard literature and the empirical entry literature. The new piece is putting a consumer belief channel inside an entry model, so you can price the trade off.

MAYA [slower, summarizing]: The takeaway. In this market, a quality standard cut the number of drugs by roughly a fifth and raised prices by about thirteen percent, and still raised welfare, mostly because it told consumers which generics to trust.
THEO: With the limits. A model infers quality, welfare turns on assumptions, health outcomes aren't measured, and the numbers are working paper vintage.
MAYA: So when you see competition fall after a regulation, ask what it did to beliefs.
THEO: Thanks, Maya. Good pills, bad scorecard.
MAYA: Thanks, Theo. That's it for this week.
