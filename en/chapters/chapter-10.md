# 10. Drawing the Work {.unnumbered}
*What should you entrust to a graph of agents?*

One afternoon, Nadia gathers a few colleagues from complaints in front of a whiteboard. She asks them to draw what happens between the arrival of a letter and the reply to the customer. They have one hour.

The drawing starts quickly, with four boxes and three arrows. Then someone says, "Except when it's a business customer." An arrow is added. "And for subsidized rates, we ask Nadia." Another. "And on Fridays too." After an hour, the board is illegible. The team discovers, a little embarrassed, that it has been working like this for years. Nadia discovers that she is a step.

This drawing is a graph. It had to exist before any agents were let loose on it.

## A Simple Word for a Simple Thing {.unnumbered}
A graph of agents can be described with three words. **Steps**, each entrusted to a program, an agent, or a person. **Handoffs**, which say what goes from one step to the next, and in what form. A shared **memory**, in which what has happened can be found again.

Every team already forms a graph. Yours has simply never been drawn, and a Nadia probably occupies an essential step in it.

The question "What can we replace part of the team with?" is therefore badly framed. You do not replace people with agents. You redistribute steps. A job is a bundle of disparate steps, tied together by history. Untie it: some go to the machine, others stay, and a few, always sacrificed for lack of time, finally emerge.

## Where Each Step Goes {.unnumbered}
For each one, ask these questions, in order. The first positive answer decides.

1. **Is there an exact answer?** An ordinary program.
2. **Does it require choosing between conflicting objectives?** A person.
3. **Is the act irreversible, or does it affect someone's rights?** A person; the agent prepares. The only exception is urgency measured in seconds: the person then decides in advance, as in Chapter 9.
4. **Does checking take longer than doing?** A person, with help.
5. **Is the necessary knowledge still in someone's head?** That person, and you begin by writing down what they know.
6. **None of the above?** An agent, with a separate check.

The agent comes last, not out of distrust but because no tool is more expensive to supervise. It is kept for the steps where nothing simpler will do.

Here is the result for a customer request.

![](../figures/figure-07.png){width=100% fig-alt="Diagram described in the text"}

People are no longer in the middle of the flow. They are at the places where there is hesitation, and at the one where the rule is changed. That leaves the dotted arrows, which people almost always forget to draw. Without them, you have a chain. With them, you have an organization that learns.

## A Complaint, Before and After {.unnumbered}
A diagram remains abstract. Here is the same decision, followed from end to end: a Verdal customer disputes a bill for a repair. On the left, what the team drew. On the right, what the department could become if it carried the exercise through. The numbers are invented, like everything else about Verdal; it is where they sit that matters.

| | Before | After |
|---|---|---|
| **Time for the customer** | About a dozen days, including half an hour of work. From memory only: nobody had measured | One day for a clear case, four for one that is passed on |
| **The rule** | In the heads of Nadia and two colleagues, who do not agree with one another | One page, signed and dated. The disagreement has been settled |
| **Who decides** | The adviser proposes, the department head signs above 200 euros | The rule, if everything matches and the action can be undone. Otherwise an adviser, with no further signature |
| **Who answers for it** | Nobody in particular | The head of customer service |
| **The check** | Three files reviewed per month, picked at the whim of complaints | A sample drawn at random each week, reviewed without seeing the agent's answer |
| **If it stops** | Not applicable | Two advisers work through files by hand every month, so as not to forget |
| **Learning** | Nothing travels up | Every new case changes the rule or alerts the repair department |

Reread the right-hand column looking for artificial intelligence. It hardly appears. The time melted away because a wait and a signature were eliminated. The agent made this progress possible. It is not its author.

The last row is the most precious. Twenty bills disputed for the same reason are not twenty complaints. They are a billing defect, and someone, in another building, needs to learn of it. If that person learns of it and changes their rule, the company is cognitive. If not, it is merely equipped.

> **Box. And outside customer relations?** The method does not depend on mail. In a workshop, the flow starts with an abnormal vibration: a program compares the reading with the threshold, an agent brings together the history and suggests a cause, a technician decides to stop the machine, and the case changes the maintenance plan. In a hospital, an agent can assemble the documents for an appointment request and flag what is missing; the order of priority stays with a caregiver. The steps change names. The question remains the same: what is calculated, what is proposed, and who signs?

## More Agents Do Not Do Better {.unnumbered}
The idea is attractive, and the temptation is to put agents everywhere: a researcher agent, a writer agent, a critic agent, a boss agent. The drawing is superb.

Researchers at Google and MIT wanted to know whether it worked. They compared 260 configurations. On a task that can be cut into independent pieces, such as a financial analysis, several agents coordinated by a leader do markedly better than one, by around 80%. On a task in which each step depends on the previous one, **every** configuration with several agents does worse, by 39% to 70%. And agents working side by side without coordination amplify errors by up to seventeen times.¹

These are test benches, and the authors explain only part of the differences. The directions are more reliable than the figures.

Another team examined more than 1,600 runs of multiagent systems to understand why they failed. The causes fall into three families: badly defined work, agents that do not pass on what they know to one another, a result never verified.²

The year's most spectacular example deserves to be read with this caution. In September 2026, OpenAI announced that it had obtained a result on the Navier-Stokes equations, a famous mathematical problem, by having some ten thousand agents work together for 88 hours.³ The presentation does not compare this result with what a single agent would have produced. So we do not know how much is due to the number and how much to the model. A special condition also made the feat possible: a field in which a program can verify the proof, line by line. Your files do not have that luxury.

Reread these three families of causes while thinking of your last reorganization. The agents have invented no pathology. They have contracted ours, at a faster rate.

## The Chain That Melts {.unnumbered}
There is an arithmetical trap that every executive should know. A step that succeeds 95 times in 100 looks very good. String five of them together: you succeed 77 times in 100. String ten: 60.⁴

Each link is solid, and the chain gives way one time in two or three.

The remedy is to insert checks that do not guess: a calculation, a comparison with the source, an imposed format. I recommend never letting more than five uncertain steps follow one another without one of these. That number is a proposal, not a discovery. The principle is more reliable than the number: **between two intuitions, a proof.**

## Five Building Rules {.unnumbered}
**One agent first.** Add a second only if you measure an improvement.

**An identified leader.** Someone or something distributes the work. You do not let agents chat freely among themselves in a system that affects customers.

**A different checker.** The verifier is not the author, and does not work in the same way. An October 2026 study compared seventeen ways of verifying the work of programming agents. Entrusting the review to a separate critic improved the success rate by about 4 to 10 points, at an additional cost of a quarter at most. Reminding the agent of its instructions helped markedly less.⁵

**A budget.** A maximum number of calls, a maximum duration, a maximum amount of money, for the whole. An agent going around in circles does not get tired, it runs up a bill.

**A stop button.** It is held by a named person, who has already tried it.

## Taking Nadia Out of the Circuit {.unnumbered}
The transformation is not decided in the software, but on the day when it is suggested to Nadia that she no longer be called on Fridays.

The way to proceed is that of the levels in Chapter 8, together with three precautions specific to teams.

**Collect before you remove.** What Nadia knows is written down, with her, and under her name. She becomes its guardian, not its victim.

**Remove nobody before there is proof.** I recommend two quarters of stable operation, and an exercise in which the team took the work back by hand. Before that, the gains are a promise.

**Consult before starting, not before finishing.** Chapter 13 is devoted to this subject, which books from across the Atlantic deal with in a footnote.

A study of employees at a large technology company who had been given artificial "teammates" describes a discomfort that dashboards do not see: unspoken rules, trust, and the division of roles fall out of order.⁶ The agent does not know that you do not interrupt a colleague in the middle of a crisis. Nobody thought of teaching it that, because nobody had ever noticed the rule.

## How Far Will This Go? {.unnumbered}
I steer clear of prophecy, but one measurement gives food for thought. The *Remote Labor Index* has agents carry out real projects normally entrusted to freelancers. In October 2025, the best system succeeded at 2.5% of them. In November 2026, 41%.⁷

This progress rules out two lines of reasoning. The one that says "they will never manage it" was refuted in thirteen months. The one that says "they are managing it" forgets the remaining 59%, and the fact that these projects stand alone: no in-house software, no unhappy customer, no responsibility over time.

So do not build your organization on today's limits, nor on tomorrow's promises. Build a graph in which a step can be moved without redrawing everything. I venture only one prediction: the distribution will change.

## Rehearse Before You Perform {.unnumbered}
The graph is drawn, the agents are ready. Must you let them loose on real customers to find out what they are worth?

Suppose that Verdal wants to entrust an agent with dispatching repairs. Before trying it outside, the team builds a replica of the department from its traces: calls, rounds, parts, durations. Then it has the replica replay the month of November. On screen, the last job ends at five in the afternoon. In reality, it ended at seven.

Where did the two hours go? The technicians smile. The key is at the neighbor's. The boiler is hidden behind three cords of firewood. The customer has a story to tell. None of this appears in a computer log, and the agent would have promised half the county appointments that could not be kept.

This replica bears a fashionable name, the **digital twin**. The expression covers three objects, which Wil van der Aalst, a specialist in process analysis, and two colleagues invite us to distinguish.⁸ The *model* is drawn by hand, and no longer moves when reality changes. The *shadow* feeds on traces and follows reality, without acting on it. The *twin* acts in return: a forecast delay automatically triggers a new organization of the work. Many twins sold under that name are shadows, and a good shadow already renders great service.

Industry uses them for its factories, and telecommunications has standardized their architecture for its networks.⁹ For a workflow, I would proceed in four stages.

- **Replay the past.** The replica must reproduce what happened last month. If it cannot, find out why before going any further.
- **Try the change.** A new rule, one more agent, a missing part, a surge in requests.
- **Verify outside, on a small scale.** The simulation predicted an effect. Was it observed?
- **Open the loop in steps.** Those of Chapter 8, with a signature for every rule that is changed.

## Between the Screen and the Cellar {.unnumbered}
The difficulty lodges at the border between the digital and the physical world. Three things cross there, and each needs someone to answer for it.

| What passes | The question to ask | The trap |
|---|---|---|
| **What goes up** from the field to the replica | What do the sensors see, and what do only people see? | Taking what is recorded for what happened |
| **What comes down** from the replica to the field | What can it trigger on its own, and how is that undone? | A perfect order for a world that has changed since this morning |
| **The gap** between what was predicted and what was observed | Who reads it, and what gets corrected: the replica, or the department? | Adjusting the model until it stops contradicting |

The third row is worth the other two. The two hours in November are not a calculation error. They are what Verdal did not know about itself.

## Why Not Copy the Whole Company? {.unnumbered}
If the replica of one department teaches so much, why stop there? You will be offered the twin of the entire company, with its teams, its markets, its decisions, and a screen from which to steer it all. On that scale, I consider the idea a bad one. Van der Aalst, whose work has made these replicas possible, nonetheless writes with his coauthors that most organizations cannot create a twin that captures reality well, and that the idea is more vision than fact.⁸ The reasons add up.

**A company has no edge.** A machine ends where its casing ends. Where does Verdal stop? Its suppliers, its customers, the weather decide part of its days. Moreover, its processes compete for the same people at the same moment, so that describing one, then another, does not give you the whole.⁸

**It hides part of itself from itself.** Kalle Lyytinen, Barbara Weber, Markus Becker, and Brian Pentland have examined the question for those who design organizations. Many conflicts, they recall, lie dormant beneath truces that nobody mentions, until the day they break.¹⁰ No log records a subject that people avoid.

**It changes as it lives.** A piece of metal wears according to known laws. An organization learns, forgets, works around. It is not only the model's values that move but its very structure.¹⁰ The copy would have to be remade every time the original understood something, which, in a cognitive enterprise, means all the time.

**Its orders go through people.** Between the screen and the effect, someone interprets, discusses, or refuses. According to the same authors, the automatic loop holds only in the parts that are fully automated.¹⁰ Lyytinen adds that the mere presence of the twin would alter the organization being observed.¹¹ Everyone would start working for the model.

**It will be wrong on the day it needs to be right.** When there is a sudden break, a predictive model fails, however much data had been accumulated beforehand. The spring of 2020 showed it.⁸

The experiment has in fact been tried, on the scale of a country. In the early 1970s, Salvador Allende's Chile linked its nationalized factories to an operations room, following plans by the British thinker Stafford Beer. The project was called Cybersyn. In October 1972, a truckers' strike put it to the test. The economist Sebastian Edwards went back over the figures in 2026: the priority sectors held up better than expected, but mostly those whose supply chains were simple. Food, where the most coordination was needed, drew no measurable benefit from it.¹² The statistics are fragile, the indication precious: the operations room protected what was easy to protect.

There remains an objection of principle. The consultant Bertrand Duperrin puts it well: to simulate is not to govern.¹³ A model retains the sequence of tasks, not the reasons that drive them, and it sets neither the priorities nor the acceptable risk. If it starts doing so, responsibility slides from the executive to the tool. I would add two more down-to-earth dangers. Such a replica would bring together in one place everything a competitor or a hacker would like to know about you. And it would measure durations, hence people: that is a matter for Chapter 13 before it is one for IT.

**You can rehearse a flow. You do not rehearse a company.** What you do need is a map of the whole, rough and shared: that of Chapter 14. A map does not claim to be the territory. It says whom to warn.

The same caution applies to artificial populations, meant to replace customers or employees in a study. Agents fed with interviews reproduce fairly well the answers real people give to surveys;¹⁴ other work, on a larger scale, shows their weaknesses.¹⁵ You cannot simulate an opinion you did not ask for.

## What If I'm Wrong? {.unnumbered}
**Writing the graph down may freeze it.** A team is also worth what it improvises. If the drawing becomes law, the intelligence Nadia put into it will be lost. So I suggest counting the times people step outside it, and worrying if that number falls to zero.

**Agents may learn to do without a drawing.** More capable models plan long pieces of work on their own. I do not conclude that the graph becomes useless. A plan the machine invents anew each time is a plan nobody answers for. The paths can be left to it, not the checkpoints. Research seems in fact to be coming back to the drawing from another side: a team at Google obtained better results by giving its agents a written graph of the procedure, which the system corrects by comparing its failures and its successes.¹⁶ The graph has not disappeared. It has learned to revise itself.

**The twin of the entire company may yet come.** Some signs point that way. PepsiCo announces, with Siemens and Nvidia, 20% more throughput and up to 90% of problems spotted before construction.¹⁷ This concerns factories and warehouses, and the press release does not say whether these gains were measured or simulated. More troubling: in a fictional company, agents whose every decision was checked against a model of the whole ended up with 1,366 customers, compared with 773 for those that saw only their dashboard.¹⁸ Its authors sell the method, and the trial takes place entirely inside a computer. What I take from it is that agents need a shared view. A shared view is not a copy.

**Not all work is a flow.** Negotiating, inventing, and consoling do not divide up well. For those trades, leave the whiteboard alone.

## Try This on Monday {.unnumbered}
Make the drawing. One hour, one team, a single type of request. Circle in red every step where someone says, "That one, I'm the one who knows."

Do not talk about agents that day. Say thank you, photograph the board, and ask yourself what would happen if one of the people circled won the lottery.

---

### Notes {.unnumbered}
1. Yubin Kim et al., *Towards a Science of Scaling Agent Systems*, arXiv 2512.08296; summary by Google Research, January 28, 2026. Preprint from a model provider. Beyond a success rate of about 45% with a single agent, adding more tends to worsen the result.
2. Mert Cemri et al., *Why Do Multi-Agent LLM Systems Fail?*, NeurIPS 2025, arXiv 2503.13657. Failure rates of 41% to 87% across seven open systems from 2024-2025.
3. OpenAI, presentation of the result, September 8, 2026. The statement treated includes an external force, the company says it is not claiming the Millennium Prize, and credit for the work is disputed: see NYU Shanghai, *OpenAI Navier-Stokes proof credit dispute*, and NPR, September 22, 2026. One of the mathematicians in the dispute works at Anthropic.
4. Author's calculation, assuming independent steps: 0.95⁵ ≈ 0.77; 0.95¹⁰ ≈ 0.60.
5. Zhengxin Zhang et al., *Rethinking Verification in Agent Harnesses*, arXiv 2610.34577, October 27, 2026 (Cornell and Alibaba). Average gain of 5.9 to 9.5 points on one test, 3.9 to 6.6 on the other; programming tasks, easier to verify than many case files.
6. Rida Qadri et al., *Working with Agentic "Teammates"*, arXiv 2609.29901, September 2026. Qualitative study; abstract consulted.
7. Scale AI and Center for AI Safety, *Remote Labor Index*, arXiv 2510.26787, 240 projects; value of November 10, 2026, known through a secondary source. The leading system on that date is an Anthropic model.
8. Wil van der Aalst, Oliver Hinz, and Christof Weinhardt, "Resilient Digital Twins," *Business & Information Systems Engineering*, vol. 63, 2021, pp. 615-619. Editorial, with no survey of its own.
9. International Telecommunication Union, Recommendations ITU-T Y.3090 (2022) and Y.3092 (2024); TM Forum, *Digital Twin for Decision Intelligence*, July 2026.
10. Kalle Lyytinen, Barbara Weber, Markus C. Becker, and Brian T. Pentland, "Digital Twins of Organization: Implications for Organization Design," *Journal of Organization Design*, vol. 13, no. 3, 2024, pp. 77-93. Theoretical article: no company twin is tested in it.
11. Bastian Wurm et al., "Digital Twins of Organizations: A Socio-Technical View on Challenges and Opportunities for Future Research," *Communications of the Association for Information Systems*, vol. 52, 2023, pp. 552-565. Report on a 2021 panel discussion; the participants also consider these twins useful.
12. Sebastian Edwards, *Networked Information and Industrial Output: Evidence from Chile's 1972 Truckers' Strike*, NBER Working Paper no. 35002, 2026; abstract consulted. Twenty sectors, monthly data; gap at the edge of the usual statistical threshold (p = 0.10). Some sectors also received military help with distribution.
13. Bertrand Duperrin, "Jumeau organisationnel : simuler sans gouverner," March 25, 2026. A practitioner's blog post.
14. Joon Sung Park et al., *Generative Agent Simulations of 1,000 People*, arXiv 2411.10109, 2024, since published under the title *AI Simulations Grounded in Rich Self-Reports Increase Accuracy and Reduce Distortion*.
15. Tianyi Peng et al., *A Mega-Study of Digital Twins Reveals Strengths, Weaknesses and Opportunities*, arXiv 2509.19088, 2025, since retitled *Digital Twins as Funhouse Mirrors*; Wang et al., *LLM-based Human Simulations Have Not Yet Been Reliable*, arXiv 2501.08579, version 3, July 2026.
16. Yuxing Lu et al., *Procedural Graphs: Self-Evolving Execution Structures for LLM Agents*, arXiv 2609.09153, September 2026. Preprint from a model provider.
17. PepsiCo, press release of January 6, 2026. Company figures, presented with its suppliers.
18. Fernando Redivo, "Why AI Agents Need a Digital Twin to Run a Business," System Dynamics Society, November 11, 2026, based on work by Kim Warren and Adam McCombs. Thirty-six-month simulation; 900 customers at the start.
