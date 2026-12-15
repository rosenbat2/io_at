---
title: Did German carmakers collude on pollution? Alé-Chilet, Chen, Li & Reynaert (REStud 2026)
date: 2026-12-14
status: ready
paper: Alé-Chilet, J., Chen, C., Li, J., and Reynaert, M. (2026). Colluding Against Environmental Regulation. Review of Economic Studies 93(1), 35-71. DOI 10.1093/restud/rdaf024.
link: https://doi.org/10.1093/restud/rdaf024
sources_read: the open MIT CEEPR working paper WP 2022-002 (posted January 2022, an October 2021 draft per its text), essentially complete including conclusion, references and appendices A1 to A5, read in two passes through an automated extraction tool that returned detailed summaries of the text rather than the raw text; plus the published abstract and bibliographic details from the RePEc listing. The published REStud article was not read.
summary: Three German carmakers coordinated on smaller exhaust-fluid tanks, which let each of them weaken its NOx control. The authors build a model of how colluding lowers expected penalties under imperfect monitoring, estimate it with European car-market data, and find that the collusion raised producer and buyer surplus but cost society billions of euros in health damage.
caveats: Every figure comes from the 2022 working-paper version, and the published abstract reports a different welfare range (roughly one point six to five point six billion euros, against the working paper's roughly zero point eight to four point four), so the published numbers differ. The extraction showed small inconsistencies in the working paper: the scenario three welfare entries do not add up exactly, a sentence about lambda and a lower bound looks garbled, the text cites an undiscounted fine total of two point seven billion that I could not reconcile with the 875 million euro figure, and a couple of trunk-space percentages in the text do not appear in the appendix table. Figures and tables were not viewed directly. The paper studies one case, cannot separate its three mechanisms, observes no non-collusive benchmark, counts only fine-particulate health damage from NOx, and says it does not discuss the legality of the firms' conduct. Remarks about antitrust law, the welfare standard and enforcement design are the hosts' commentary, not results in the paper.
---
# Script for a ~20 minute episode. Numbers only from the Alé-Chilet, Chen, Li and Reynaert working paper (CEEPR, 2022 posting). Style in [brackets]; <short pause> and |backchannels| are Gemini TTS markup.

MAYA [curious, conversational]: Most of the cartel cases we talk about are about prices. <short pause> Today's is about a tank. Specifically, the tank that holds the urea solution in a diesel car. And the question is whether three German carmakers agreeing to keep that tank small was a cartel against the environment.
THEO: A cartel over a fluid tank. Okay. That is not the cold open I expected.
MAYA: I know. But stay with me, because the economics is actually the interesting part. The firms didn't agree on a price. They agreed on a technology choice, and the paper argues that agreeing made it cheaper for each of them to break an environmental rule.
THEO: Cheaper how? Breaking the rule is breaking the rule.
MAYA: Cheaper in expected penalty terms. That's the claim. If a regulator can't observe true emissions and can only punish firms it catches, then misbehaving together might cost each firm less than misbehaving alone.
THEO: Huh. So collusion as a way to reduce your own expected fine. |Right.| That's a new one for me.
MAYA: The paper is Colluding Against Environmental Regulation, by Jorge Alé-Chilet, Cuicui Chen, Jing Li and Mathias Reynaert. It's in the Review of Economic Studies, volume ninety three, issue one, twenty twenty six.
THEO: And what did you read?
MAYA: The open working paper from the MIT energy and environmental policy center, posted in January twenty twenty two. I read essentially all of it, including the conclusion and appendices, but through an extraction tool that handed me detailed summaries, and I didn't see the figures or tables directly. The published abstract gives a different welfare range from the working paper, so treat the numbers today as working paper numbers.

THEO: Okay, set the scene. What actually happened?
MAYA: The technology is called selective catalytic reduction, S C R. It sprays a urea based fluid into the exhaust to turn nitrogen oxides into harmless gases. The fluid lives in a dedicated tank, and the car has to be refilled with it.
THEO: And the Euro six standard is what made this matter.
MAYA: Right. For diesel passenger cars, Euro six cut the nitrogen oxide limit from zero point one eight to zero point zero eight grams per kilometer. That is a big cut, and S C R was one of the main ways to hit it.
THEO: And the tank is the cost center? Why would size matter?
MAYA: Two reasons the paper stresses. A bigger tank takes up trunk space, which customers care about. And, as I'd put it, a bigger tank lets you dose more fluid per kilometer without making the driver refill it constantly. The paper says the carmakers designed refills to line up with the annual maintenance visit, so the tank size is tied to how much fluid you can spray.
THEO: So a small tank is a commitment to under dose. You physically can't clean the exhaust as much.
MAYA: That's the logic. A smaller tank and a lower dosage save trunk space and cut refills, at the price of less NOx cleaning.
THEO: Who's the working group?
MAYA: BMW, Daimler and Volkswagen, including their subsidiary brands. Their engineers met regularly in what the paper calls the Circle of Five. The European Commission opened the case with inspections in October twenty seventeen, an in depth investigation in September twenty eighteen, a statement of objections in April twenty nineteen, and a decision in July twenty twenty one.
THEO: And the fines?
MAYA: About eight hundred seventy five million euros after discounts, split roughly three hundred seventy three million for BMW and five hundred two million for Volkswagen. Daimler was the whistleblower and avoided a fine the paper puts around seven hundred twenty seven million euros.

THEO: Let me make sure I have the framing. This is collusion on a technology, not a price. What's the theory of why it pays?
MAYA: There's a regulator who sets an emission standard but can't observe true emissions. A firm can misreport at the point it brings a car to market. If it's caught, it pays a penalty, which depends on how likely it is to be caught and how big the penalty is. The firm picks whether to comply or not.
THEO: Standard enforcement setup.
MAYA: Then the paper layers collusion on top, and gives three mechanisms by which joint noncompliance lowers a firm's expected penalty. The first they call diffusion of responsibility. If everyone did it, the blame is shared.
THEO: Reputation damage gets split three ways.
MAYA: Exactly. The second is skin in the game. If several firms are in it together, each has a stake in everyone staying quiet, and nobody wants to be the one who breaks. The third is reduced detection. If all the firms do the same thing, it's harder to point at one as the outlier.
THEO [skeptical]: Those are three separate stories. Can the data tell them apart?
MAYA: No. And the authors say so. With one case, they can't separately identify the three mechanisms. They quantify the combined effect, and they do a decomposition for the reputation piece, which I'll get to.
THEO: Fine. What's the formal result?
MAYA: Proposition one says a colluding firm's expected penalty is no higher than if it deviated alone, and strictly lower when the firm's variable profit rises with its rivals' abatement. In plain terms, you gain more from cutting corners when your rivals are cutting them too, because you aren't the one who looks dirty.
THEO: Hm. That last bit is carrying weight. Profit increasing in rival abatement.
MAYA: It's the business stealing flavor. If rivals invest in a cleaner, bigger tank, they lose trunk space and you steal customers with a small one. If everyone agrees to a small tank, nobody's stolen from.

THEO: Okay. Data. What do they observe?
MAYA: Registrations and prices from a commercial data provider, J A T O Dynamics, for seven European markets that cover about ninety percent of the European market, from two thousand seven through twenty eighteen. Then tank size, trunk space and emission technology from the German automobile club, A D A C. And on road emission tests from Emissions Analytics.
THEO: How big are the samples?
MAYA: The demand regressions use about two hundred thousand observations. The main set of Euro six S C R diesel cars is around eight hundred vehicles, and, as I read it, only about eighty four of them have on road test data.
THEO: So the emissions evidence is thin.
MAYA: On the on road side, yes, it's thin. The tests find that about seventy four percent of tested diesel vehicles exceed the limit on the road, with an average exceedance factor of about three. But the paper leans on tank size and dosage rather than measured emissions for the main counterfactuals.
THEO: What does it say about dosage?
MAYA: On comparable lab cycle vehicles, the working group's dosages come out about eight percent lower than rivals'. That's the descriptive evidence that the group did something different.

THEO: Now the identification question. What's the counterfactual? What would the cars have looked like without collusion?
MAYA: This is the hard part, and the authors are candid. They don't observe non collusive behavior at all. So they build scenarios. In the compliant counterfactuals the carmakers meet the standard by dosing at a given rate. The paper uses a two percent dosage case, a three percent dosage case that it treats as the main one, and a three percent case with thirty percent higher fuel consumption.
THEO: Why the extra fuel consumption?
MAYA: As I read it, a stricter compliant design may cost something in fuel use, so the third scenario is the pessimistic case for compliance. Importantly, the authors also show a median matching alternative, and say its welfare results are close to the two percent case.
THEO: So it's scenario analysis, not a natural experiment.
MAYA: Yes. It's a structural paper. The demand side is a random coefficients logit, estimated by G M M, with the usual B L P style instruments, cost shifters, and one that's specific here, gross trunk space.
MAYA: Exactly. And it's the estimate that makes the paper possible. Consumers value the trunk space of an average sixteen liter tank at about two hundred eighty three euros. And one liter of tank cuts trunk space by about zero point nine one liters.
THEO: So the benefit of the small tank to the buyer is a few hundred euros per car.
MAYA: Right. And then the supply side. Marginal costs come from Bertrand first order conditions. The paper puts the S C R system at about five hundred forty three euros, and the fluid at about thirty six euros per liter. And here's something that matters for the story: it finds no statistically significant cost savings from the smaller tanks for the working group.
THEO: Interesting. So it isn't about saving on cost.
MAYA: It's about demand. Small tanks mean more trunk space, which buyers pay for, and the group coordinated to offer it.
THEO: Which sounds like a pro consumer story, until you count the pollution.

THEO: Alright. Results. Start with the penalty reduction, because that's the paper's headline mechanism.
MAYA: The estimate is that joint noncompliance cuts the working group's expected penalties, relative to each deviating alone, by about one hundred eighty eight to nine hundred seventy six million euros across the scenarios. By firm, roughly fifty four to two hundred seventy two million for BMW, thirty eight to one hundred seventy seven million for Daimler, and ninety six to five hundred twenty eight million for Volkswagen.
THEO: And the mechanisms?
MAYA: The paper says joint shocks diffuse somewhere between sixteen and eighty one percent of the reputation damage. And between twelve and thirty nine percent of the profit gains from violating come from business stolen from rivals inside the working group. So the group wasn't just stealing from outsiders.

THEO: Now welfare. This is the number everyone will quote.
MAYA: Main scenario, the three percent dosage case, in billions of twenty eighteen euros. The working group's profit goes up by about one point seven seven. Buyer surplus goes up by about three point two six. Other firms' profits move by almost nothing, about minus zero point zero three. And the health damage from the extra NOx is about seven and a half billion.
THEO: So producers and buyers gain around five billion, and the pollution costs seven and a half.
MAYA: Net welfare is about minus two point five billion in the main scenario. Across all three scenarios, the working paper's range is about minus zero point seven eight to minus four point four four billion.
THEO: And the published version?
MAYA: The published abstract says roughly one point five seven to five point five seven billion. So the loss range moved up in the final paper. I can't tell you why, because I haven't read the final text. It could be a re estimation, a change in the damage parameters, or something else.
THEO [wry]: So if you want the one number, don't quote the working paper.
MAYA: Right. Quote the abstract of the published article, and know the direction is the same: a net social loss despite higher buyer and producer surplus.
THEO: How does the health number get built?
MAYA: Carefully, and with conservative choices. The excess NOx across the scenarios is roughly thirty four, a hundred and six, and a hundred eighty kilotons. Damage per kilogram comes from a published estimate, about seventy eight dollars in twenty thirteen dollars, which rests on a value of a statistical life of about seven point six million dollars. They use a six percent discount rate, a fourteen year vehicle life and twenty thousand kilometers a year.
THEO: And what's left out?
MAYA: A lot. They say these are fine particulate health damages only. No ozone, no agricultural damage, no visibility, no recreation, none of that. So the authors argue the true damage is higher.
THEO [skeptical]: Let me push on the bigger structural worry. The net welfare is the difference between two big numbers, buyer surplus and health damage. Both depend on a counterfactual nobody observed.
MAYA: Yes. That's why the confidence intervals matter, and the authors give conservative ones. In the main scenario the net welfare interval runs from roughly minus four point four to minus zero point five billion. So it's negative, but the lower end is close to zero.
THEO: So not a knife edge, but not a slam dunk either.
MAYA: That's how I'd put it.

THEO: Let's talk about the policy piece, because that's what makes this an I O paper and not just a collusion paper.
MAYA: The paper borrows an idea from Che and Kim, a residual claim. The thought is, if you make the cartel bear the whole welfare loss it creates, its incentives line up with the regulator's. The cartel only does what's good overall.
MAYA: Same logic, applied to a group. And then they ask: how far are actual penalties from that? They define a ratio, lambda, which is the group's profit gain divided by the loss that a residual claim would impose. Lambda between zero and one means the regime is not collusion proof.
THEO: And the numbers?
MAYA: In the three scenarios lambda is about zero point four six, zero point four one and zero point three nine. In the main case, zero point four one.
THEO: And what does that mean in words?
MAYA: It's an upper bound on how likely firms have to think it is that they'll face the residual claim for them to still collude. If they believe the chance of paying the full welfare loss is below about forty one percent, collusion is worth it.
MAYA: And they note that to repair the harm ex post, penalties would have to be somewhere around one point four six to seven point three seven billion euros, against the Commission fines on the order of hundreds of millions.
THEO [pointedly]: So what was needed is something like two to eight times what was fined.
MAYA: By my arithmetic, roughly, yes. Though I'd be careful: this is an ex post calculation, and the authors say detection is imperfect, so deterring ex ante would need even larger fines for the cases you do catch.
MAYA: Right. And there's a robustness version, a conservative case where the group only adopts lower dosages, and there lambda rises to about zero point five five, with net welfare around minus zero point seven three billion. So the regime still isn't collusion proof, but it's less far off.
THEO: And what do the authors conclude?
MAYA: Two things. Antitrust and environmental enforcement are complements: an antitrust case can catch noncompliance that environmental monitoring misses. And environmental policy should be built so that it is robust to the three mechanisms. They don't discuss the legality of what the firms did.

THEO: Okay, here's where I put on the referee hat. Start with the thing you flagged. One case.
MAYA: One case, one industry, one set of firms. The three mechanisms aren't separately identified, and there's no variation in whether collusion happened. So the estimate of how much collusion lowered the penalty rests on the model and on the counterfactual dosages.
THEO: Second, inference. How careful are the standard errors?
MAYA: The paper says they don't fully account for variability from the demand stage. It gives a bootstrapped interval for the fluid cost coefficient, roughly seventeen to fifty five euros, and builds the welfare intervals from a hundred draws of the demand and cost parameters, which it calls conservative.
THEO: Okay. Third, and this is the one I really care about. Is the collusion causal for the lower dosage? Or would these three firms have chosen small tanks anyway because they share a customer base and a design culture?
MAYA: That's the question I'd most want answered. The paper's evidence is that the group's dosage is lower than rivals' on comparable vehicles, and that the Commission found an actual agreement. But a skeptic could say that shared engineering practice, not an agreement, explains the similarity.
THEO: So does the paper take a position on that?
MAYA: As far as I read, and this is my reading, it takes the Commission's finding as the starting point and models the consequences. That's a reasonable choice for a paper about the effects, but it does mean the paper isn't testing whether the agreement caused the dosage gap.

THEO: Practitioner question. What should an agency economist take from this?
MAYA: A few things, and I'll mark them as my take. One, the harm from a technology agreement may not show up in prices at all. In this paper, buyers are better off. A price based screen would find nothing.
THEO: Which raises the welfare standard question. If you apply a consumer welfare standard, buyers gained.
MAYA: Right, and that's the uncomfortable part. The loss is an externality borne by people who aren't in the market. I'm not a lawyer, so I won't say what that means for the legal test. But the economics says the narrow buyer surplus view misses the harm.
THEO: And the second thing, for me, is the penalty design. If joint noncompliance really lowers the expected penalty, then a regulator that pursues each firm separately is giving a discount to coordination.
MAYA: That's the complementarity argument. An environmental regulator who can't see emissions well, together with an antitrust authority that can see agreements, is a much stronger system than either alone.

THEO: Let me try to connect this to the neighboring literature. We did the bid rigging paper earlier in this series.
MAYA: The Slovak procurement one, yes. There the cartel was manipulating who gets to bid. Here the cartel is manipulating what gets built. Both are cases where looking only at prices would miss part of what the cartel is doing. That's my framing, not the paper's.
THEO: And the previous two episodes were about merger efficiencies and monopsony. This one goes back to coordination, but it's non price coordination, which gets less attention.

MAYA [slower, summarizing]: So, the one line version. Three German carmakers coordinated on small exhaust fluid tanks. The authors estimate that it lowered each firm's expected penalty and raised profits and buyer surplus, but the added pollution cost society more than that, on the order of billions of euros. And that fines on the scale of what was imposed are well short of what would make the cartel bear the harm.
THEO: And the honest limits. One case, a constructed counterfactual, working paper numbers that moved in the published version.
MAYA: Right. If you're going to cite a figure, go to the published abstract, and if you want the mechanics, the working paper is open and readable.
THEO: Thanks, Maya. That one will stay with me. A cartel over a tank.
MAYA: Over the size of a tank. That's it for this week.
