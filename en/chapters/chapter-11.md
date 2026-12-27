# 11. Five Around the Table {.unnumbered}
*What is the right size for a team?*

The work is drawn, the steps are distributed. How many people does it take to run it?

Two images of the future are in circulation. In the first, a lone person, surrounded by agents, runs the equivalent of a company. In the second, nothing changes: you keep the team of nine people, and give each of them an assistant.

The first image makes people dream, the second reassures them. Both strike me as false. AI does reduce the useful size of a team. But it does not reduce it to one, and the reason has nothing to do with productivity.

In July 2025, the Commonwealth Bank of Australia announced the elimination of 45 customer service jobs, taken over by a voice bot. According to the union, calls increased, overtime was offered, and team leaders were answering the phone themselves. In August, the bank reversed its decision. It spoke of an error, admitted that it had not taken all the relevant considerations into account, and apologized to the employees.¹

Forty-five jobs is not many for a bank. The admission is rare, and precious: the tool existed, the staffing calculation was wrong.

## Why Teams Grow, and What They Lose by It {.unnumbered}
Frederick Brooks was running a large, late software project at IBM. He resorted to the usual remedy: he reinforced the team. The delay got worse. In 1975 he drew from it a law that has remained famous: adding people to a late project makes it later.²

The explanation is a matter of arithmetic. In a group of five, there are ten pairs of people who have to get along. At seven, twenty-one. At ten, forty-five. Hands are added, relationships multiply. A consultant, V. A. Graicunas, had made a similar calculation as early as 1933, counting subgroups as well: a manager goes from 100 possible relationships with five subordinates to 222 with six.³

We underestimate this cost, all the more so when the team is large. Researchers showed it with a simple construction set. For two people, the assembly took 36 minutes of cumulative work; for four, 53. The participants had predicted 23 and 30.⁴

As for the preferred size, an old study by Richard Hackman and Neil Vidmar puts it at around 4.6 people.⁵ This figure is quoted as if it were a law of nature. It measured a feeling, that of being neither too many nor too few. Let us keep it as a landmark.

If coordination costs so much, why form large teams? Because enough hands and skills had to be brought together. AI weakens precisely that reason.

## Why the Ceiling Is Coming Down {.unnumbered}
The most instructive experiment was carried out at Procter & Gamble, with 791 professionals asked to come up with new products. Some worked alone, others in pairs, with or without AI. One person alone with AI reached the quality of a pair without it. The tool partly erased the border between trades: technical people proposed more commercial ideas, and commercial people more technical ones.⁶

If each person covers more ground, there is less need for a sixth and a seventh specialist. The benefit of one more person falls. The cost of relationships does not. The balance point moves downward.

The study has two limits. It was a one-day exercise, not a service to be kept running for three years. And the pair with AI hardly did better than the lone person with AI, hence a hasty conclusion: "Teams are no longer any use."

Another experiment invites caution. With 2,234 participants writing advertisements, pairs made up of a human and an AI produced 50% more per person. But their texts were also more alike.⁷ Output rises, diversity dwindles. And from diversity comes the idea nobody was expecting, and often the warning too.

In October 2026 three authors at Google DeepMind gave this intuition a theoretical form. They separate two qualities that people confuse: competence, which does a task well, and coordination, which makes it possible to grow without getting in one another's way. In their model, humans with complementary talents can beat an AI that is stronger than the average human, because copies of the same model share the same weaknesses. A more competent AI can reduce the size of companies. An AI that coordinated better than we do would do the opposite, and suddenly.⁸ These are equations, not observations. I take from them a question to ask every year: are our agents working better, or are they working better *together*? Only the second answer should make you redraw the org chart.

## Why the Floor Is Not Coming Down {.unnumbered}
Now imagine the lone, brilliant person, surrounded by agents. She has built a system that handles customers' requests. It works.

Who checks? She does. Who decides what is acceptable? She does. Who answers when she is on vacation? Nobody. And on the day she leaves, who knows how it works?

These questions ignore speed and are aimed at what an organization must guarantee. Four obligations follow, and they form a floor.

- **Whoever builds does not judge their own work.** This is an old rule in accounting and aviation.
- **Everything critical is known by two people.** Otherwise, a case of flu becomes an incident.
- **Someone answers for the result to customers.** That person knows the business, not just the tool.
- **Someone is there when it stops.**

Count them up. One business owner, two people who build, one who evaluates: four. One to keep it running: five.

## The Team of Five {.unnumbered}
I therefore recommend a cell of five, with a tolerance of four to six.

| Role | Number | What agents take on | What they do not take on |
|---|:---:|---|---|
| Business owner | 1 | Summaries, follow-up | Setting what is acceptable, answering for it |
| Builders | 2 | A good share of the code, tests, documentation | Choosing the architecture, understanding where it touches the rest |
| Evaluator | 1 | Running the checks | Saying what a good answer is |
| Operator | 1 | Monitoring, first diagnosis | Deciding to stop |

These are roles before they are positions. An evaluator or an operator can serve several cells; they cannot evaluate what they have built.

| | Small company | Large company |
|---|---|---|
| **Business** | The head of the company or a manager | One person responsible per cell |
| **Building** | One person and a contractor | Two people |
| **Evaluation** | Someone from the business who has built nothing | One person, sometimes shared between cells |
| **Operation** | Shared or entrusted to a third party | One person, sometimes shared between cells |

Below four, a role or a backup is missing. That can be accepted for a few months of exploration, with no customer at the end. Above six, there must be a good reason: a heavily regulated field, several countries. From nine up, split.

I owe the reader a clarification. I have found no study that compares, over several years and in real conditions, teams of three people equipped with agents and larger teams. Anyone who presents you with a proven ideal size is going too far, myself included. What you have just read is an argument. Its assumptions are on the table; you can contest them one by one.

## The Other Team, the One That Handles the Flow {.unnumbered}
The cell of five builds and maintains. Another team works with the agents every day: advisers, supervisors, case managers. How many are needed?

Ratios circulate: one human for ten agents, for fifty, for a hundred. They are meaningless. In 2004, robotics specialists established what determines the number of machines an operator can follow: the time during which each one manages by itself, relative to the attention time it demands.⁹ Ten agents that keep calling exhaust their supervisor. A hundred silent agents cost nothing, until the day they all call at once.

Staffing must therefore cover the most demanding of three needs.

**Supervise**: deal with the cases the machine sends back, and check a few others.

**Take over**: carry out by hand the vital part of the service if everything stops. After what we saw in the introduction, this is no longer a textbook hypothesis.

**Pass on**: train enough beginners to still have experts in five years.

Take a department that handles ten thousand files a month. Before, it employed about fifteen people. If the machine sends back one file in five, four people are enough for supervision. But handling 40% of the flow by hand in the event of an outage takes six.¹⁰ The right number is not four. It is at least six, perhaps more once you count the next generation.

Going down to four brings a visible saving and creates an invisible risk. It is like selling your insurance policy and booking the sale price as profit.

Verdal did not even do this calculation. In complaints, eleven departures out of forty jobs are not being replaced. Nobody chose twenty-nine. It is what remains when you let the age pyramid decide.

## What to Do with the Difference? {.unnumbered}
Between fifteen and six, there are nine people. A chapter on team size cannot pass over them in silence.

There are three paths. The first is to do more: absorb growth, handle the requests that used to be turned down, call back forgotten customers. The second is to change jobs: steer people toward work that is short of hands. The third is to eliminate the jobs.

The third exists, and I will not deny it. It is, however, in the minority. In a Gartner survey of 275 customer service leaders in the summer of 2026, 21% said they had reduced their adviser headcount because of AI; 71% were moving advisers to other roles.¹¹ And I note that those who move fast sometimes retrace their steps. In 2026, the American company Block announced that it was cutting its workforce from more than 10,000 to fewer than 6,000 people.¹² A few weeks later, the press reported that a handful of employees had been called back.¹³ Two public cases, this company and the Australian bank, prove nothing. They illustrate a belated truth: you discover what a person knew once that person is gone.

Each path has its reasons. Only one position is indefensible: not choosing, leaving nine people in uncertainty and counting their time as a gain. If the destination of the time freed up cannot be written down, it will have none, and your teams will have understood that before you.

## The Dream of the One-Person Company {.unnumbered}
Let us come back to the first image. It is not absurd. People on their own will, with agents, launch activities that yesterday required ten employees. Some will do very well.

But look at what they are selling when they grow. The first big customer asks who takes over in case of absence, who checked the data, who is insured. That customer is not buying output, but someone who will answer for it tomorrow. **You can produce alone. You cannot be reliable alone for very long.**

## What If I'm Wrong? {.unnumbered}
**Agents could hold the roles I reserve for humans.** Why not an evaluator agent, independent of the builder agent? It is useful, and the previous chapter recommended it. But models share some of their errors, as we saw in Chapter 8. A check that is wrong at the same time as what it checks is checking nothing. If that changed, my number would come down.

**Five is too many for a small company.** Yes, if each one had to have everything. The same person can hold two roles, and operation or evaluation can be shared between companies. What matters is knowing which role you do not have.

**I may be underestimating the pleasure of being many.** Large teams are slow, and they are also places where people learn, laugh, and can be replaced without drama. Teams of five that were highly efficient and very lonely would be a bad bargain. They will have to be given neighbors.

**Some measurements contradict me, and others reassure me.** In 2016, researchers entrusted a complex task, mapping a crisis from messages, to 47 teams of one to thirty-two people. Each person slackened a little in the large groups. Yet the largest did better than an equal number of isolated people.¹⁴ When a job divides up well and urgency is in charge, five will not be enough. Conversely, American start-ups born with AI employ about a quarter fewer people than their peers, for a comparable valuation.¹⁵ Neither of these studies is about a department established within a large company. My number holds for the cell that builds, and it is still awaiting its proof.

## Try This on Monday {.unnumbered}
Take the team that runs your most important system. Cross out a name on the list at random. What stops? Cross out another. Keep going until it is impossible to work.

The number left on the board is your floor. It is rarely the one in the budget.

---

### Notes {.unnumbered}
1. *Information Age*, Australian Computer Society, August 21, 2025. The information on call volume comes from the FSU union; the article does not give the bank's version on this point.
2. Frederick P. Brooks, *The Mythical Man-Month*, Addison-Wesley, 1975.
3. V. A. Graicunas, "Relationship in Organization," 1933, cited by Ethan Mollick, "The Organizational AI Gap," *One Useful Thing*, November 30, 2026.
4. Bradley R. Staats, Katherine L. Milkman, and Craig R. Fox, "The team scaling fallacy: Underestimating the declining efficiency of larger teams," *Organizational Behavior and Human Decision Processes*, vol. 118, no. 2, 2012, pp. 132-142.
5. J. Richard Hackman and Neil Vidmar, "Effects of Size and Task Type on Group Performance and Member Reactions," *Sociometry*, vol. 33, no. 1, 1970, p. 37, via "The power of number 4.6," *Fortune*, June 12, 2006. Groups of 2 to 7 students, on fifteen-minute tasks. Participants said to what extent their group seemed too small, then too large; 4.6 is the point where the two curves cross (Sheila Margolis, "What Is the Optimal Group Size for Decision-making?," January 2011). The abstract of the study does not give the figure of 4.6; it indicates that size had little bearing on performance and that pairs were the most satisfied. Abstract consulted, full text still to be obtained.
6. Fabrizio Dell'Acqua et al., "The Cybernetic Teammate: A Field Experiment on Generative AI and Teamwork," *Organization Science*, vol. 37, no. 4, 2026. Several authors belong to the company studied.
7. Harang Ju and Sinan Aral, *Collaborating with AI Agents*, arXiv 2503.18238, October 2026 version.
8. Alex Imas, Andrew Koh, and Shane Legg, *Organizing Intelligence*, Google DeepMind, October 29, 2026. Theoretical economic model; the authors specify that it does not commit their employer, which sells AI models.
9. Dan R. Olsen and Stephen B. Wood, "Fan-out: Measuring Human Control of Multiple Robots," *CHI 2004*. The transposition to software agents is the author's.
10. Constructed example: 10 minutes per file before, 110 useful hours per person per month, 5% of files not sent back checked in 8 minutes, files sent back handled in 12 minutes.
11. Gartner, survey of 275 customer service leaders, July-August 2026, published on November 5, 2026. The same survey records hiring freezes at 45%.
12. Announcement of February 26, 2026, reported by The Block and by *Fortune*, April 17, 2026.
13. Technext, March 19, 2026, from messages by about four employees; according to one of them, the company cited an administrative error. See also Gartner's forecast, February 2026, that half of the companies that reduced their customer service in the name of AI would rehire by 2027: it is a forecast, not an observation.
14. Andrew Mao, Winter Mason, Siddharth Suri, and Duncan J. Watts, "An Experimental Study of Team Size and Performance on a Complex Task," *PLoS ONE*, vol. 11, no. 4, 2016, e0153048. Online experiment, predating generative AI. The comparison is between teams and people alone, not several small teams.
15. Hyunjin Kim and Rembrand Koning, *AI-Native Firms*, INSEAD, Working Paper 2026/46/STR, July 2026. Companies that went through Y Combinator or were funded by venture capital between 2020 and 2024. Abstract consulted.
