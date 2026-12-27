# 8. When the Machine Hesitates {.unnumbered}
*How do you decide without certainty?*

An insurer wanted to know whether its experts agreed with one another. The same files were given to several underwriters, professionals in charge of setting the price of a policy, and their answers were then compared. Management expected a gap of around 10%. The median gap was 55%.¹

The price offered to a customer thus depended, in good part, on whose desk the file had landed on. Nothing had signaled this, because no file had ever been handled twice. Why would anyone have done that?

I think of this story every time someone tells me: "We can't entrust that to an AI, it doesn't always give the same answer." It varies, indeed. So do we. With this difference, that in its case the variation can be counted.

It will be said that this is only about money. Legal scholars studied asylum claims in the United States. At the Miami court, a Colombian applicant had a 5% chance of winning before one judge, and 88% before another, in the same building.² Unlike the insurer's files, these were not identical. But it is hard to attribute the whole gap to that difference.

## A Machine That Does Not Repeat Itself {.unnumbered}
We grew up with obedient software. The same input produces the same result, and any deviation signals a fault. A language model obeys another logic. Engineers put the same question a thousand times to a model set to be as constant as possible. They obtained eighty different texts.³ The cause lay in the mechanics of the server, whose load slightly altered the calculations.

This variation can be reduced, though it does not disappear everywhere, and that is not the main point. Imagine a system that invariably repeats the same error: perfectly stable, and perfectly harmful.

So the right question is not "How do we get a machine that is certain?" It is: **how do we make a solid decision with an opinion that is not always solid?** Doctors, judges, and team leaders answer it every day, armed with rules, second opinions, and a signature.

## The Model Proposes, the Rule Decides {.unnumbered}
This chapter rests on one principle. You do not ask the model to decide. You ask it for a proposal, then you apply a rule written in advance, which says what to do with it. Three outcomes are possible: carry it out, pass it on to a person, or refuse.

Let us go back to Verdal's refund. The model reads the letter, finds the order, and proposes to accept. An ordinary check, with no artificial intelligence, verifies that the order exists, that the deadline has been met, that the amount is right. The rule says: if everything matches and the amount is below such and such, we pay; at the slightest discrepancy, a person looks into it.

The model may hesitate, err, change versions. The rule does not vary. It is readable, it bears a name and a date, and it can be discussed. The uncertainty remains, but it is confined within an enclosure that is itself certain.

## How Much Is an Error Worth? {.unnumbered}
It remains to set the limit. From what level of reliability do we let something through without rereading it? Many companies leave this question to their IT staff, as a mere setting. Yet it is about money and responsibility.

Suppose that a review costs 8 euros and that an error costs 60. Reviewing every file to avoid one error in a hundred would be absurd: you would spend 800 euros to save 60. The calculation is reversed when the machine is often wrong. Here the balance sits at around 87% correct answers. Above that, reviewing costs more than it brings in. If the error costs 800 euros, you have to reach 99%.⁴

These figures are invented for the example. The reasoning holds everywhere, and it has two consequences.

The first is that there is no such thing as a "good reliability rate for AI." There is one for each decision. To demand 99% everywhere is to forgo easy gains; to settle for 90% everywhere leads to an accident.

The second is that not everything converts into euros. Refusing a loan, rejecting a job application, cutting a line on which a hospital depends: here calculation is no longer enough, and you keep a person in the decision even when the machine is excellent. The threshold says what is profitable. It does not say what is acceptable.

## Three Ways to Be Falsely Reassured {.unnumbered}
**"It always gives the same answer."** Consistency is not accuracy. We have just seen this.

**"Three models agree."** The idea is appealing: ask for several opinions and follow the majority. But the models have read more or less the same texts. On a large set of questions, when two of them were wrong, they gave the same wrong answer six times out of ten.⁵ Their disagreement is a useful warning. Their agreement proves nothing. Verification demands something better than one more model: a calculation, a source, a fact.

**"Zero errors during testing."** After a hundred cases without a fault, you can only conclude that the error rate is probably below 3%. At ten thousand files a month, that leaves room for three hundred errors. To get below one error in a thousand, it would take about three thousand faultless cases.⁶ No pilot sees that many. Verdal had gathered fifty. Fifty successes out of fifty still leave room for one error in seventeen. Trust, then, is not obtained in the laboratory.

## Trust Is Earned on the Job {.unnumbered}
It is acquired as it is with a person. Nobody grants signing authority to a new recruit on the first morning, or keeps them under observation for two years. You give them a piece of work, you review it, you space out the reviews, you widen the scope. One serious mistake, and you go back a step.

I suggest four levels.

| Level | What the machine does | What the human does | What allows you to move up |
|---|---|---|---|
| **1. Shadow** | It handles the real files, with no effect | Works as before, then the results are compared | It agrees with the team as often as the team's members agree with one another |
| **2. Proposal** | It proposes | Approves each case, and contests some | The errors are known, the threshold is set and signed |
| **3. Bounded execution** | It acts alone on simple cases that can be undone | Handles the cases passed on and checks a sample | The results hold over time, taking back control by hand has been tried |
| **4. Delegation** | It handles the everyday flow | Sets the rules, deals with the exception, can stop everything | Nothing is ever settled: oversight continues |

Three remarks on this ladder.

**Human oversight does not shrink, it moves.** At level two, you check files. At level four, you check a rule, deviations, and trends. This is a different and more demanding job, and it requires preparation. Chapter 9 shows what it costs to neglect that.

**You move up decision by decision.** A company is not "at level 3." Its refunds of under fifty euros may be there, its disputes are at level two, and certain decisions will never go beyond level two. That is why delegating everything at once makes no sense: it would mean applying to every decision the trust that only a few have earned.

**You must be able to go back down.** The return to the level below is decided in advance, with a threshold, and requires no meeting. Trust that you do not know how to withdraw goes by another name: dependence.

Each level also has a date. A decision that stays in the shadows for a year is not prudent, it is abandoned. When the date comes, you move up, correct, or stop.

## And When the Model Changes? {.unnumbered}
Providers are constantly replacing their models. Must everything start over each time? That is the fear of companies trapped in endless experimentation.

The enclosure provides the answer. What you have built around the model remains intact: your reference cases, your checks, your threshold, your levels. The newcomer takes the exam its predecessor had passed. If it succeeds, it takes over after a brief spell in the shadows. If it fails, you keep the old one as long as it is available, or you go down a level.

The examiner ages too. At Netflix, one AI judges the texts another writes to explain a recommendation, hundreds of thousands of them every week. The company does not take this judge for granted: people score about three hundred cases a week, and a procedure provides for recalibrating the judge if its opinion drifts too far from theirs.⁷ An automatic check left unchecked is one more opinion.

The first launch into service is long because the exam has to be written. The next ones are short because it exists. To master your own intelligence is, at bottom, to be able to change students without losing the school.

## Who Decided? {.unnumbered}
One day, something will go wrong, and someone will ask the question. There is one forbidden answer: "It's the system."

If the case was handled automatically, the person who set the rule decided. If the case was passed on, the person who settled it decided. There is always a name. If it cannot be found, AI has nothing to do with it: nobody had agreed to answer for it.

European law points the same way. When a decision has legal or significant effects on a person, the GDPR limits the use of fully automated processing. In 2023, the Court of Justice of the European Union ruled that producing a score could already constitute such a decision, if its recipient relies on it decisively.⁸ I draw from this a lesson that goes beyond the law: a human who approves without looking is not deciding. They are lending their name.

The trace must therefore be kept. Asking the machine again what it answered last month proves nothing, since it may give a different answer. You keep what it proposed, the rule in force, and the person's name.

## What If I'm Wrong? {.unnumbered}
**Models may become so reliable that all this will seem excessive.** They are progressing fast. But the thresholds I propose adapt by themselves: a better model moves up more quickly. If the ladder became useless, it would show in the figures, and only a little paper would have been wasted.

**Measuring may cost more than deciding.** That is true of small, rare decisions. For those, there is no need to build an enclosure: keep a person, or accept the error. This method is for what recurs or for what matters.

**The levels may serve as an alibi.** One can settle into them as people used to settle into pilots. Of all the risks, this is the one I take most seriously; hence the date and the person responsible attached to each level.

## Try This on Monday {.unnumbered}
Choose a decision your team makes several times a week. Take five files already dealt with, erase the answer, and give them to three colleagues, separately. Compare.

If they agree, you have your rule: write it down. If they do not, you have just made an important discovery about your company, and no AI had anything to do with it.

---

### Notes {.unnumbered}
1. Audit reported in Daniel Kahneman, Olivier Sibony, and Cass R. Sunstein, *Noise*, 2021, from the review by Theodore Kinni, *strategy+business*, May 19, 2021. A single insurer; the value does not transpose to other trades.
2. Jaya Ramji-Nogales, Andrew I. Schoenholtz, and Philip G. Schrag, "Refugee Roulette: Disparities in Asylum Adjudication," *Stanford Law Review*, vol. 60, no. 2, 2007, p. 295. Data from January 2000 to August 2004.
3. Horace He and Thinking Machines Lab, *Defeating Nondeterminism in LLM Inference*, September 2025. The essay also shows that a modified engine makes the thousand answers identical, at the price of slower computation.
4. Example constructed by the author. Rule: execute without review if the probability of a correct answer exceeds 1 − C / L, where C is the cost of the review and L that of the error. The reviewer is assumed here to detect every error; if they detect only a share d, the threshold becomes 1 − C / (d × L).
5. Elliot Myunghoon Kim, Avi Garg, Kenny Peng, and Nikhil Garg, *Correlated Errors in Large Language Models*, ICML 2025. About 60% of cases, versus one third expected by chance, on multiple-choice questions.
6. Statistical calculation at 95% confidence, for independent and representative cases. For fifty faultless cases, the bound is about 5.8%.
7. Emma Yanyang Kong et al., *The Lifecycle of LLM-as-a-Judge for Large-Scale Recommendation Explanations*, arXiv 2608.18300, August 2026. The company's own account of its system. Recalibration is provided for, but had not yet been triggered in service when the article was written.
8. Court of Justice of the European Union, December 7, 2023, *SCHUFA Holding (Scoring)*, C-634/21; Article 22 of Regulation (EU) 2016/679 (GDPR), which provides for exceptions. Wording checked against the operative part of the judgment; review by a lawyer advised.
