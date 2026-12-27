# 15. Rebuilding IT Without Breaking Everything {.unnumbered}
*What do you do with what already exists?*

One weekend in April 2018, the British bank TSB changed its IT system. Five million customers moved from one platform to another. The data arrived intact. It was the platform that did not hold: it failed immediately, and every branch was affected. The return to normal had to wait until December. The bank paid 32.7 million pounds in redress, and its regulators fined it 48.65 million.¹

The firm in charge of the investigation dwelt on a decision made much earlier: to switch everything over at once. According to the firm, the bank had not examined whether this was the right method, nor what it was risking, and the board had not really debated it.² TSB disputes part of the report.

A decision had slipped in there, unnoticed. That point alone holds my attention. The previous chapter said what had to be built, the floor of memory. This one asks how to install it in a house where people are living, without cutting off the water.

## You Do Not Replace, You Surround {.unnumbered}
AI is giving new life to an old dream, that of the great replacement of old systems. Since machines write code, some say, let us rewrite everything. Of all the errors mentioned in this chapter, this one strikes me as the most expensive. Writing code was never the longest stage. Finding out why the old code behaved the way it did takes far longer, and your teams have often forgotten.

In 2004 the consultant Martin Fowler proposed another image, borrowed from a plant.³ Certain figs germinate in a tree, grow down around the trunk, take root, and one day the tree in the center has disappeared. You do the same with a system: you give it a facade, you move one function behind it, then another. At each stage, the whole works. And you can stop along the way without having lost anything.

![](../figures/figure-11.png){width=100% fig-alt="Diagram described in the text"}

The last box is the most neglected. A function that is not switched off bides its time, like Knight Capital's in the previous chapter.

## Reading Is Not Acting {.unnumbered}
Let us turn to your old systems. Memory makes it possible to bypass them for reading: you install a clean facade in front of them. It does not make it possible to bypass them for acting. If the management software offers no safe way of recording a change, and above all of undoing it, no agent will ever work in it, however intelligent.

Your technical debt can therefore be seen differently. It is usually measured in years and maintenance costs. Measure it in lost autonomy: up to which level of Chapter 8 does this system allow you to climb? You may discover that your most antiquated software bothers nobody, while another, fairly recent, is holding back three trades.

A word of warning. Do not put the modernization of that system in the AI budget. Both projects are legitimate, and they fail as soon as they are married, each waiting for the other.

## A Country Without a Great Reservoir {.unnumbered}
Can hundreds of systems be connected without pouring everything into one? A country has been doing it for a quarter of a century.

At the turn of the 2000s, Estonia wanted its public bodies to talk to one another. It did not build a central database. Each register stays with whoever is responsible for it. Between them, it installed an exchange layer, X-tee. Joining requires approval. Reading a piece of data also requires the agreement of its holder. Everything is encrypted, every request leaves a trace, and the traces are chained together so that none can be discreetly erased.⁴ The Estonian administration gives an example: checking a car used to take three police officers and twenty minutes; now it takes one officer and two seconds.⁵

The Estonian administration is talking here about its own work, and a small country that started from very little is not a large group weighed down by forty years of history. But the principle fits into four lines. One owner per piece of data. One common socket. One permission per use. One trace per reading. **They did not centralize the data. They centralized the way of asking for them.** It was for public service counters. One would not design IT for agents any differently.

## What Becomes of Applications? {.unnumbered}
We read that applications are going to disappear. They brought together three things: a screen, rules, data. The screen can now be made on demand, or be absent. The rules gain from leaving the software to become readable and open to discussion. The data remain in the registers.

The application is therefore coming undone, partially, slowly, and unevenly. A billing system that works has no reason to become a conversation. What is moving is everything that consisted in opening five screens to bring together five pieces of information. In a service company, that is a substantial part of the day.

Do not hope, either, that this new whole will be better ordered than you are. Melvin Conway wrote it in 1968: an organization that designs a system produces a copy of its own communication structure.⁶ If three departments do not talk to one another, you will have three memories. Verdal has six, one per use. There could be no better portrait of its program.

To name the layer that will coordinate all this, Fred Cavazza speaks of an "agentic operating system."⁷ The expression is a good one if it denotes a function: giving agents an identity, distributing rights, following what they do. It becomes dangerous if it denotes a single product, because you would then be handing memory, rules, and coordination to a single provider. The model can be replaced. The system that connects everything cannot: it holds the history of the way you work. **It is there, and not in the model, that you get locked in.** Put off this choice until you have seen a first case running for real.

## What Becomes of the IT Department? {.unnumbered}
That leaves the team itself, until now at the service of other people's requests. People brought it a need; it returned an estimate and a date. That counter is emptying. A department can now make its own agent in a week, without telling anyone.

It does not hold back. In a July 2026 survey of 685 chief information officers, 84% admitted that employees create agents and applications faster than they can be governed. Another result is more worrying still. Asked who is responsible for a failing agent, the respondents were split almost evenly: a joint team, central IT, the data team, security.⁸ A responsibility shared among four no longer belongs to anyone.

## SaaS Had Already Told This Story {.unnumbered}
Hand everything over to the business: the idea seems new, and yet your IT teams have already lived through it. When software became online subscriptions, the famous SaaS, a sales director could buy a tool with a credit card, with no server, no project, and without asking. The cloud extended the movement: a few clicks were enough to open a machine.

As early as 2011, the Cigref, which brings together the large French companies that use digital technology, described the scene. Vendors were courting business departments directly without worrying about integration, and projects could lose months to it, sometimes years.⁹ Twelve years later, the Clusif, the French association for digital security, was still drawing up the balance sheet: subscriptions paid for on expense reports, services discovered the day access to them is lost, costs that nobody controls. It did not blame the business alone. An IT department that was too slow, with no catalog and discouraging procedures, had its share.¹⁰

The way out was a compromise, not a victory. The business kept the choice of its tools. IT stopped making everything and began to supply what connects them: a single identity, connections, a catalog, contracts negotiated once for everybody. **The same story is starting again with agents, and we already know how it ends.** We may as well spare ourselves the ten years in the middle.

One difference, however, forbids copying the solution as it stands. Online software stored your data elsewhere. An agent acts, and takes part in the decision. The forgotten subscription cost money; the forgotten agent goes on replying to your customers.

The temptation is to take back control by prohibiting. Chapter 2 showed how little is gained by that. I propose another division.

**The business builds what resembles it.** The step, the rule, the screen. It answers for them.

**IT builds what everyone shares.** The floor of memory, the identity of agents, rights, budgets, traces, the sockets through which registers are read and written. IT people speak of *enablers*: ready-made building blocks that allow others to move forward without starting from scratch. It sets few rules, and those are not open to discussion.

**It administers the examination.** No agent goes live without having passed its reference cases. The business writes the cases. IT runs the exam, and runs it again whenever the model changes.

**It validates what is shared and what is signed.** When an agent born in one department interests three others, IT decides whether it becomes a shared service, with someone in charge, a level of quality, and a budget. And no AI contract goes for signature without its reading it, alongside purchasing and the lawyers. Five lines interest it: who owns the instructions, the rules, and the traces; where the data go; what notice is given before a change of model; how you leave, and in how much time; what it costs if use is multiplied by ten. It has a few days to reply, failing which the credit card will be back in service.

Large French groups are organizing themselves this way. A Cigref report of December 2026, led by the chief information officers of Vinci and LVMH, recommends a common environment, open and reversible, a register, and a designated person responsible for each agent. IT is described in it as a facilitator, without becoming a bottleneck. At Veolia, a shared platform has some 40,000 daily users, and an internal marketplace makes it possible to take up a colleague's agent rather than make another.¹¹ The report rests on what these groups say about themselves, without publishing any figures for gains. The direction, for its part, is clear.

The IT budget is transformed by the same movement. It used to finance projects, destined to end; it must now finance a commons, which has to be maintained. No business department will ask for this line, since it benefits everyone. Top management must therefore defend it itself. And if IT is judged only on its costs, it will follow the incentive: it will rent everything, including what should have been kept.

People change too. Fewer will be needed to write code to order, and many more to connect, evaluate, operate, and stop at the right moment. According to another survey, 89% of chief information officers say they are more responsible for redesigning work than for infrastructure itself.¹² The ambition may raise a smile. But if they are right, they deserve a seat where the organization is decided, and the question put to everyone else: for what result do they answer?

At Verdal, IT discovered the sixth use when it received an invoice.

## In What Order? {.unnumbered}
A chief information officer who has read this far asks where to begin on Monday, with last year's budget. Here is my answer.

1. **One question, one trade.** Choose the one people ask most. It will tell you which registers you need to be able to read. Three or four, rarely more.
2. **A read-only facade** in front of those, with the rights of the person who is asking.
3. **A single action**, the most frequent, with its undo button. This is where you leave the demonstration behind.
4. **The common sockets**, drawn from this first case and not designed in advance: identity, budget, trace.
5. **Something you switch off.** A report, an export, a screen. If nothing has been switched off after a year, you have not rebuilt your IT. You have added another.

By design, none of these stages requires you to have chosen the model or the platform. The model is plugged in at the end, and can be unplugged.

## What If I'm Wrong? {.unnumbered}
**By always surrounding, you never replace.** I fear this more than anything. An elegant facade can hide for twenty more years a system that has become incomprehensible. Hence the fifth stage, and the idea of counting switch-offs as much as launches.

**AI may rewrite old systems in a month.** It is progressing fast in this field. If it succeeds, it will still have to be proved that the new does what the old did. Only cases to which the answer is known allow that. Those who have written them will switch first.

**Letting the business build is to repeat the spreadsheet mess.** It is possible. The SaaS episode showed it. My answer lies in common sockets, in the examination, and in the review of contracts, not in prohibition. A spreadsheet never took an exam. An agent has to.

## Try This on Monday {.unnumbered}
Ask your IT department for the list of what has been switched off in the past year. Not replaced, not modernized: switched off.

If the list is empty, choose the first line together.

---

### Notes {.unnumbered}
1. Financial Conduct Authority, press release of December 20, 2022. Total fine from both authorities, after a 30% discount for settlement. The bank had 5.2 million customers.
2. Report by the law firm Slaughter and May, November 2019, from *ITPro*. TSB points to a configuration error between two data centers that were supposed to be identical.
3. Martin Fowler, "StranglerFigApplication," martinfowler.com, June 29, 2004.
4. Estonian Information System Authority (RIA), *Introduction of X-tee*, page updated on November 16, 2022. Project begun around 1998, live in the early 2000s.
5. European Commission's Estonian fact sheet on X-Road, *Interoperable Europe*. Figure supplied by the police and border guard, with no independent measurement.
6. Melvin E. Conway, "How Do Committees Invent?," *Datamation*, April 1968.
7. Fred Cavazza, "La transformation agentique des entreprises requiert un système d'exploitation agentique," December 7, 2026. See also, on the vendor side, ServiceNow, *AI Passport*, press release of October 15, 2026, on the identity of agents.
8. Dataiku and The Harris Poll, *Global AI Confessions Report: CIO Edition*, September 24, 2026, from *The Next Web*. 685 chief information officers in eight countries, including France, surveyed in July. Survey commissioned by a vendor that sells agent supervision.
9. Cigref, *Le SaaS dans le SI de l'entreprise. La vision des grandes entreprises*, October 2011, p. 4. The report already observed that the role of IT was moving toward assembling services and managing contracts (p. 18).
10. Clusif, *Shadow IT à l'ère du cloud*, March 2023.
11. Cigref, *Déploiement des IA agentiques à l'échelle*, December 2026, from *IT Social*, December 10, and *IT for Business*, December 17, 2026. About forty participants.
12. Thoughtworks, *Global CIO Survey 2026*. 3,200 chief information officers. Self-reported survey by a consulting and development firm.
