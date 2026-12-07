---
title: Does monopsony over inventors slow growth? Lehr (Econometrica, forthcoming)
date: 2026-12-07
status: ready
paper: Lehr, N. H. (forthcoming). Does Monopsony Matter for Innovation? Econometrica, forthcoming (listed on the Econometric Society's forthcoming papers page; the manuscript read is marked Submitted to Econometrica).
link: https://www.econometricsociety.org/publications/econometrica/forthcoming-papers/0000/00/00/Does-Monopsony-Matter-for-Innovation/file/23856-3.pdf
sources_read: the open manuscript PDF on the Econometric Society's forthcoming-papers page, marked Submitted to Econometrica and undated (main text, appendices A and B, and most of the references; the last few lines of the reference list were cut off), read as automatically extracted text in three focused passes; the journal's final published version, the online supplement and the replication files were not read
summary: A structural study of whether employers' wage-setting power over corporate inventors lowers U.S. innovation and growth. Instrumental-variables estimates say larger firms face a much less elastic supply of inventors, and a calibrated growth model turns that into a growth loss of about a tenth of a percentage point a year and a welfare loss of about eight percent.
caveats: Figures come from the undated submitted manuscript and may differ from the final published version. The extraction showed small inconsistencies, so counts and some table values are given approximately: the text says 810 firms while a table says 811, the roughly 17,200 firm-year sample differs from the 12,729 observations used in the main regression, the sample filters are described differently in the text and the appendix, and the table notes mention different fixed effects than the text. Inventor wages are proxied by R&D spending per inventor and inventor counts come only from patents. The elasticity is estimated at the firm level with a stock-return instrument. The welfare number is model-based, and the paper's own alternative calibrations span roughly four to sixteen percent. The paper does not itself analyze merger review or noncompetes beyond mentions in the introduction; remarks about antitrust practice, the instrument's timing and the size of confidence intervals are the hosts' commentary, not results in the paper. Figures and a few garbled formulas in the extracted text were not verified.
---
# Script for a ~20 minute episode. Numbers only from the Lehr manuscript (submitted to Econometrica, undated). Style in [brackets]; <short pause> and |backchannels| are Gemini TTS markup.

MAYA [curious, conversational]: Here's a question that merger reviewers don't usually get to ask. <short pause> Suppose the big firms that do most of the corporate research have some power over the people they hire. Not over the price of their product. Over the wages of their inventors. Does that slow down the whole economy?
THEO: Slow down growth. That's a big claim for a labor market story.
MAYA: It is, and the answer in today's paper is yes, by a number you can say out loud. About zero point one two percentage points of annual growth, and about eight percent in consumption equivalent welfare.
THEO: Eight percent. |Hm.| Okay, I'm already reaching for my skeptic hat.
MAYA: Good, because the chain from "inventors are underpaid" to "growth is lower" has several links. The paper is Does Monopsony Matter for Innovation, by Nils Lehr, who is at the International Monetary Fund. The author notes that the views are his own. It's listed as forthcoming at Econometrica.
THEO: And what did you read?
MAYA: The manuscript posted on the Econometric Society's forthcoming papers page. It's marked "submitted to Econometrica" and undated, so the final published text could differ. I read the main text and the appendices, but not the online supplement or the code.
THEO: Got it. So numbers are from that manuscript.
MAYA: Right. Let me give you the structure, because it's the usual three-part structure for this kind of paper. A growth model with monopsony in it. An empirical estimate of how much monopsony there is, using firm-level data. And then a calibration that asks what growth would look like without it.
THEO: Model, estimate, counterfactual.
MAYA: Exactly. And the middle piece is where I'd spend most of our time, because that's where a referee would spend theirs.

THEO: Before that, define monopsony for me. In this paper, what does it mean?
MAYA: It means each firm faces an upward sloping supply of inventors. Inventors have idiosyncratic preferences over employers, in the spirit of the work by Card, Cardoso, Heining and Kline. So if a firm cuts wages a bit, it doesn't lose all its inventors, only some. That gap is what lets it pay less than marginal product.
THEO: So it's the preference based story, not the search friction story.
MAYA: The paper says it builds on preference based models, in contrast to outside option models. And the key object is the inverse labor supply elasticity. How much does a firm have to raise the wage to hire one percent more inventors?
THEO: And if that's zero, the labor supply curve is flat, and the firm is a price taker.
MAYA: Right. The wedge in the firm's first order condition is one plus that elasticity. So if the inverse elasticity is zero point three eight, which is the paper's average estimate, inventors get paid roughly seventy two percent of what they add at the margin.
THEO: One over one point three eight.
MAYA: That's the arithmetic, yes.

THEO: Okay, setting. Where does the data on inventors come from? Because wages for inventors is not a variable I know in any big data set.
MAYA: This is the first thing to understand, and the paper is upfront about it. It's a sample of publicly listed firms, nineteen seventy five to twenty nineteen. R and D spending, employment and stock returns come from Compustat. Patents come from the crosswalk built by Kogan, Papanikolaou, Seru and Stoffman, plus the patent office's PatentsView database.
THEO: So inventors are people named on patents.
MAYA: Yes. Inventor employment at a firm in a year is the count of distinct inventors on patents the firm filed that year that were later granted. And the inventor wage is a proxy: R and D expenditure divided by that inventor count.
THEO: Hold on. R and D expenditure includes materials, equipment, whatever. That's not a wage.
MAYA: The author flags exactly that. About twenty one percent of R and D is non labor, so the National Science Foundation figure for the labor share is about seventy nine percent. And he flags that patents miss researchers who haven't patented in a given period, and that patents lag the projects.
THEO [skeptical]: So the dependent variable is spending per patent author, and the regressor is the count of patent authors. Those share a denominator problem.
MAYA: That's my commentary, not something the paper dwells on. The author argues that the patent based error is small and biases things downward, and he deals with the non labor share in the calibration.
THEO: Downward meaning toward finding less monopsony.
MAYA: That's the argument, yes. Now the sample. After dropping firms with very low R and D, very few patents, or fewer than five years of data, the text reports about seventeen thousand two hundred firm year observations and about eight hundred ten firms. On average about a hundred thirty inventors and eighty five patents per firm year. The paper says this covers more than eighty five percent of Compustat R and D.

THEO: Okay. Identification. How do you estimate a labor supply elasticity for a firm?
MAYA: The regression is simple to write down. The change in the log inventor wage, regressed on the change in log inventor employment, with industry by year fixed effects and controls. The coefficient on employment growth is the inverse elasticity. The changes run from two years before to three years after a base year.
THEO: So a five year difference.
MAYA: Yes, which is why he calls it a medium run elasticity. Although I'll flag that the text is a bit inconsistent about whether to call it medium run or contemporaneous.
THEO: And OLS is biased, I assume.
MAYA: Biased downward. If inventors suddenly find a firm more attractive, the firm hires more and pays less, so you'd see employment up and wages flat or down. That masks the upward slope.
THEO: So you need a demand shifter that moves hiring without moving supply. What's the instrument?
MAYA: The firm's stock market return. Following a recent paper by Seegmiller. The idea is that stock returns reflect productivity or demand shocks that make the firm want to expand R and D. And the exclusion restriction is that returns affect inventor wage growth only through employment growth.
THEO: Okay, here's my problem. Why can't stock returns also reflect labor supply shocks? A great discovery makes a firm prestigious, inventors want to work there, supply shifts out, and the stock also jumps.
MAYA: He raises exactly that. He gives that example, that productivity shocks can improve employer prestige, and argues that if it's stronger at large firms, it would bias the estimate downward, so the numbers would be conservative. He also raises equity based pay, where returns could mechanically move wages. His mitigation is the long differencing window and that stock grants are one off, with details in the supplement, which I didn't read.
THEO: And the timing? You use one year of returns to explain a five year change in wages.
MAYA: That's a point I noticed too. The text doesn't discuss whether that timing mismatch matters. I'd put that on my list of things to ask.
THEO: Is the first stage strong?
MAYA: Reported first stage F statistics are sixty eight in the baseline, and forty and twenty seven in the size interaction. A footnote says a ten percent rise in firm valuation is associated with about a two percent rise in R and D employment.
THEO: So it's strong. The worry is validity, not relevance.
MAYA: That's how I'd summarize it.

THEO: Results. Table two, I assume.
MAYA: Table two. The average inverse elasticity is zero point three eight, standard error about zero point one six. So a ten percent increase in inventor employment requires about a three point eight percent higher wage. And the paper says a firm would lose about twenty six percent of its inventors if it cut their wages by ten percent.
THEO: Ten divided by zero point three eight.
MAYA: Yes, about twenty six. And my back of the envelope from the standard error is a confidence interval from roughly zero point zero seven to zero point seven. That's my arithmetic, not the paper's.
THEO: So wide, but away from zero.
MAYA: Right. Now the size split, which drives everything downstream. He interacts employment growth with an indicator for above median prior inventor employment. For smaller firms the coefficient is essentially zero, about zero point zero zero three, standard error about zero point one three. For larger firms the interaction is about zero point six seven, standard error about zero point two two. So the inverse elasticity for larger firms is around zero point six seven.
THEO: Which means a large firm that cuts wages ten percent loses only about fifteen percent of its inventors, and pays about sixty percent of marginal product.
MAYA: Yes, and those two figures appear in the paper's conclusion. Ten over zero point six seven is about fifteen, and one over one point six seven is about sixty.
THEO: Okay. So small firms look like price takers, big firms look like monopsonists, with inventors paid sixty cents on the marginal dollar.
MAYA: That's the pattern. And he does a second split, using firms with above median returns to R and D, built from patent valuations. Low return firms have about zero point one, high return firms about zero point five seven.
THEO: Which he says is closely aligned with the size result.
MAYA: He does, though zero point five seven and zero point six seven aren't identical. And in that case the text itself notes that R and D returns reflect frictions beyond labor market power, so it isn't a pure monopsony measure.
THEO [skeptical]: Let me push on one thing. These are firm level elasticities. If I'm an antitrust economist, what I usually want is a market level object. Concentration, labor market definition.
MAYA: The paper's answer is that the firm level elasticity is the relevant object for the firm's hiring decision. And the footnote cautions that these elasticities don't imply lower wage levels at small firms, since marginal products could differ.
THEO: Fair, but it does mean the paper says very little about where the market power comes from.
MAYA: Agreed. It's a reduced form object that the model then treats as given, preference based.

THEO: Robustness, before we leave the evidence?
MAYA: The text reports, qualitatively, that results hold up to controlling for inventor quality, shifting the window by a year, and alternative inventor counts. An alternative instrument, productivity shocks from Imrohoroglu and Tuzel, gives similar results with a weaker first stage. The numbers are in the supplement, which I didn't read, so take that as the paper's claim.

THEO: Now the model. Why do I need a growth model at all? I have an elasticity.
MAYA: Because the elasticity alone doesn't tell you the aggregate cost. The model is a heterogeneous firm endogenous growth model. A final goods producer uses production labor and a continuum of intermediate goods. Intermediate producers are monopolists that own patents. And a fixed mass of research firms hire inventors and materials to create new blueprints. Research firms differ in R and D productivity, and their ideas have a persistent, firm specific quality.
THEO: So innovation produces blueprints, blueprints raise the stock of ideas, and the stock drives growth.
MAYA: Right. And the monopsony part is that each research firm faces an upward sloping inventor supply curve, with the elasticity of its wage to its own employment between zero and an upper bound. Tiny firms are near the bottom of that range, effectively price takers. As firms get large, they move toward the top.
THEO: That's how the model generates size dependent monopsony.
MAYA: Exactly. And that matters for the next piece. The paper compares the decentralized equilibrium with a planner who faces no markdown.
THEO: The decentralized economy already underinvests in R and D, doesn't it? Product market monopoly, knowledge spillovers.
MAYA: It does, and the paper says so. So monopsony adds a third distortion. With homogeneous monopsony, R and D employment falls below the planner's level, but relative employment across firms isn't distorted. With size dependent monopsony, you get a level effect and a misallocation effect. Large firms are underemployed relative to the planner.
THEO: So the planner would want more inventors at the big firms.
MAYA: Right. And the paper contrasts this with a literature that finds large firms over invest in R and D, for example because of business stealing. He suggests those forces might partly offset each other in practice.
THEO: I'd like that sentence to be a bigger deal in the results. It means the sign of the misallocation depends on which distortion dominates.
MAYA: I agree, and it's a fair thing to push the author on. The policy corollary is that a uniform R and D subsidy would fix the homogeneous case, but with heterogeneous monopsony you need subsidies that rise with firm size.

THEO: Calibration. How does he pin this down?
MAYA: A mix of external parameters and moment matching. External ones include a discount factor of zero point nine seven, a markup of twenty five percent, and listed firms as five percent of firms. Targeted moments include growth of one and a half percent, the relative R and D size of listed to unlisted firms at thirty five to one, a labor share in R and D of seventy nine percent, and the two estimates we just discussed: the average inverse elasticity of zero point three eight, and the gap between large and small firms of zero point six seven.
THEO: Does the model hit them?
MAYA: Nearly all of them. The biggest miss is the small firm elasticity. The data says about zero, the model gives about zero point one four. The text says the model overstates it.
THEO: Which is conservative, in the sense that it gives small firms too much monopsony and shrinks the gap.
MAYA: Hm, I'd put that as my reading rather than the paper's. There's also untargeted validation. R and D employment's elasticity to R and D returns, about zero point two eight in the data and zero point two nine in the model. But the model generates less than half the dispersion in firm sales growth. About zero point one four versus zero point three one in the data, which the text attributes to a single source of firm level variation.
THEO: So decent on the means, thin on the dispersion.
MAYA: That's fair.

THEO: Now the counterfactual. What exactly is "removing monopsony"?
MAYA: It's a targeted subsidy that induces firms to behave as price takers. The paper is explicit that this is a corrective policy experiment, not a regulation that actually exists.
THEO: Because you can't regulate away the preference heterogeneity.
MAYA: Right. So inventors still have preferences over employers, but firms are paid to act as if they didn't have wage setting power. In the baseline, the growth rate rises from one and a half percent to about one point six two percent. That's the zero point one two percentage points.
THEO: And decomposition?
MAYA: Scaling up R and D inputs at a fixed allocation adds about zero point zero four percentage points. Reallocating across firms at constant aggregate inputs adds about zero point zero eight. So about two thirds of the growth effect comes from misallocation.
THEO: That's a striking split. Two thirds from where inventors work, one third from how many there are.
MAYA: And R and D employment rises by about four and a half percent, consumption by about zero point four percent, and welfare by about seven point seven five percent, which the paper rounds to eight. The average R and D subsidy rises by about thirty seven percentage points, and the text says R and D activity concentrates among the top firms.
THEO: Thirty seven points of subsidy to get there. That's not nothing.
MAYA: No. And the paper compares eight percent to Berger, Herkenhoff and Mongey, who estimate about eight percent welfare from production sector monopsony, and to two other papers reporting about nine percent.

THEO: And robustness of the counterfactual?
MAYA: A conservative calibration combines three adjustments: partial wage discrimination, imperfect alignment of incentives, and more creative destruction. It gives growth of about one point five nine percent and welfare of about five point eight percent. Across alternative calibrations, the paper reports a range of roughly four to sixteen percent.
THEO: That's a factor of four between the ends.
MAYA: It is, and I'd tell a listener to hold the eight percent loosely. The sensitivity is largest to the returns to scale in R and D and the intertemporal elasticity.
THEO: What about free entry? If I subsidize everyone, more firms enter.
MAYA: That's one of the more interesting extensions. With free entry, monopsony is costlier. The subsidy correction raises the number of firms by about twelve percent, growth by about zero point two four percentage points, and welfare by roughly seventeen percent. And a regulatory counterfactual without compensation leads firms to exit. As I read the text, growth falls about zero point one four points and welfare about nine percent, though I wasn't certain what the baseline for that comparison is.
THEO: So the sign flips if you just squeeze markdowns without paying anyone.
MAYA: In that version, yes. Which is an important caution for anyone thinking about antitrust style interventions in labor markets. Squeezing markdowns isn't the same as a corrective subsidy.
THEO: And how you pay for the subsidy matters.
MAYA: It does. Lump sum taxes are the main case. If you finance it by cutting untargeted R and D subsidies, the welfare gain falls to about two percent. With labor taxes, about six.

THEO: Okay. Critique time. If you were refereeing, where would you push?
MAYA: Mine, not the paper's. First, the instrument and the dependent variable. Wages are R and D spending per patent author, and the instrument is a one year stock return mapped onto a five year change. The paper discusses supply shocks and equity pay, but not the timing.
THEO: Second, the welfare number inherits the size gap, and that rests on a median split the text doesn't fully define. Third, the estimates come from listed firms, while the calibration also needs unlisted ones.
MAYA: And there are small inconsistencies in the extracted text. Eight hundred ten firms versus eight hundred eleven. About seventeen thousand two hundred observations versus twelve thousand seven hundred twenty nine in the main regression. Different sample filters in the text and appendix. Things to check against the published version, not evidence of a problem.
THEO: And the author's candor?
MAYA: He's candid about measurement and instrument validity, and on several of them he argues the bias runs toward understating monopsony. What I'd want discussed more is the sign of the misallocation, given the literature where large firms over invest.
THEO: Because if both distortions are real, the net could be smaller.
MAYA: He acknowledges they might partly offset in practice.

THEO: So what does this mean for antitrust and IO practice?
MAYA: Let me be clear that the paper itself doesn't analyze merger review or noncompetes. The introduction mentions the twenty twenty three merger guidelines and a Justice Department anti poaching case as motivation, and the policy discussion is about subsidies. Everything I say now is my commentary.
THEO: Understood.
MAYA: First, what to look for. If the monopsony that matters for innovation is size dependent, then in a merger between two research intensive firms the question is how far it moves the combined firm up the supply curve. That's the logic of the structural work by Berger, Herkenhoff and Mongey, which this paper cites for the production sector. And this paper suggests the stakes might reach beyond the workers involved, to growth.
THEO: Second?
MAYA: The remedy matters. In the model, squeezing markdowns without compensation can lower growth when firms exit. The paper doesn't model antitrust enforcement directly, so treat that as a caution, not a finding about antitrust.
THEO: And third, don't stack numbers across papers.
MAYA: Right. The paper itself says its elasticities aren't directly comparable to Seegmiller's zero point eight four for high skilled workers.

THEO: If you had to compress it?
MAYA [warm]: In this paper, larger research firms face a much less elastic supply of inventors than smaller ones, and when you put that in a growth model, the resulting underemployment, especially the way it skews inventors away from big firms, costs about a tenth of a point of growth a year and something like eight percent in welfare.
THEO: And the caveat I'd attach. The elasticity comes from stock returns and a wage proxy, the welfare number depends on the calibration, and the paper's own range runs from four to sixteen percent.
MAYA: Agreed. <short pause> That's it for this one.
