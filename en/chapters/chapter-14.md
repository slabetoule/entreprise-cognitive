# 14. The Company's Memory {.unnumbered}
*What do you really need to build?*

A new recruit arrives on Monday. Brilliant, she has read everything that has been published about your business. But she knows neither your customers, nor your products, nor the story of the March outage. She does not know that in your company the word "urgent" has two distinct meanings. And every evening erases everything she has learned.

That is the result when you plug the best model in the world into your company. At every question, it asks to be brought the necessary documents. The most widespread technique has had a name since 2020: retrieval-augmented generation.¹

People spend a great deal of time choosing the recruit. They spend little preparing what will be put into her hands the following Monday, or on the Tuesday, when she will have forgotten everything.

## Three Floors, Three Clocks {.unnumbered}
Your IT presents itself as an inventory: four hundred applications, each with its owner, its budget, its age. That list says nothing about where value comes from. Let us look instead at a building with three floors, where time does not pass at the same speed.

**On the ground floor, the registers.** Accounting, contracts, orders, stock. This is the official truth. It changes over years. It was bought at a high price, it works, and I advise you not to start with it. The next chapter will say how to come to it, one function after another.

**On the top floor, the tools for action.** Assistants, agents, screens. They change in weeks. Better get used to throwing them away.

**Between the two, memory.** This is the floor that allows a machine, or a person, to ask: what do we know about this customer, is it up to date, where does it come from, and am I allowed to see it?

As early as the beginning of the 2010s, Geoffrey Moore distinguished systems that record from those that serve the relationship.² AI reveals that a floor was missing. Most companies have a solid ground floor, a cluttered terrace, and, between the two, a fire escape made of exports and spreadsheets.

![](../figures/figure-09.png){width=76% fig-alt="Diagram described in the text"}

**If you were to build only one thing, it should be the middle floor.** The other two can be bought.

## What a Memory Must Know How to Do {.unnumbered}
People usually blame data quality, and embark on a great cleanup, often without end. Imperfect but well-presented data are enough most of the time; perfect but inaccessible data are of no use.

Four qualities matter more than cleanliness.

**It knows who is asking.** What an adviser is not allowed to see, the agent working for that adviser must not see either. The check takes place before the search. If you search everywhere, then filter, it is too late: the model has read the forbidden document, and will let something of it slip into its summary.

**It dates what it asserts.** Information three days old may be excellent or dangerous. What matters is knowing its age.

**It cites its sources.** An answer without an origin cannot be verified. And we do not trust for long someone who always replies, "I read it somewhere."

**It distinguishes what is authoritative.** The signed contract, not the draft. The version in force, not the one it replaced. This last quality is the hardest of the four, and the only one that a model will not guess.

## Start with Six Words {.unnumbered}
Before stocking a memory, people still have to agree on the words.

Take "customer." In sales, it is a company. In billing, an account. In support, the person who calls. As long as these three definitions live in three buildings, everyone gets by. The day an agent has to bring them together, it is confidently wrong.

So choose half a dozen objects, no more: customer, product, contract, incident, decision, person responsible. Write down what each one means and how they relate to one another. The software company Notion, in a 2026 guide, gives the same advice to start small.³ And look first to see whether your industry has not already done it, like telecommunications, which has shared an information model for years.⁴ A boring standard that you did not have to invent is a gift.

Do not wait for a single definition; it can take years. Write down the three meanings, how they correspond, and the name of the person who settles disputes.

"Decision" is on the list on purpose. We keep contracts, invoices, emails, rarely the reasons. Yet the most frequent question in a company may well be, "Why do we do it like that?" Software developers have a practice that can be borrowed from them: one page per important decision, with the context, the choice, and its consequences.⁵ It is never erased. Another is written to replace it.

## This Map Has a Name {.unnumbered}
Defined words, links between them, a few rules: specialists call this an **ontology**. The term comes from philosophy, where it denotes the study of what exists. Computing took it up in the early 1990s, in a more modest sense: the shared vocabulary of a field, with its objects and their relationships.⁶ The word is intimidating, the idea is crystal clear: a written answer to the question "What are we talking about here, and what depends on what?"

![](../figures/figure-10.png){width=100% fig-alt="Diagram described in the text"}

An example shows how far this reaches. One of Verdal's heating units breaks down. A search through the documents finds the emails that mention units. The map, for its part, can be traveled: from the incident to the unit, from the unit to its series, from the series to the other customers who have one, from those customers to their contracts. In Chapter 3, this path did not exist, and purchasing renewed the supplier's contract. A cognitive enterprise needs this map: it is through it that what one department learns reaches another. **Search finds what is similar. Ontology finds what is connected.** It also carries rules that a model cannot guess: a contract has only one payer, a closed incident has a cause, a decision has a name.

The effect can be measured. In 2023, three researchers put business questions to a model about an insurance database. Queried directly, it answered correctly 16 times in 100. With an ontology and the same database presented as a network of connected objects, 54 times.⁷ That is three times better, and it is still far from enough. The map assists the machine, without exempting it from the examination of Chapter 8.

Many of these projects, you should know, fail. An executive at Thoughtworks gives three reasons: the specialists in the method do not know the business, people want to describe everything before delivering anything, and the company changes faster than its map.⁸ The British mapping agency, the Ordnance Survey, had sought a remedy as early as 2008: a simplified English, so that people in the business could write the map themselves, with a specialist at their side.⁹ AI makes the idea much easier to follow. Should the business write? Yes. Should anyone make changes without a trace? No: a definition is changed like a rule, with a date, a reason, and a signature.

Hence my six words. They are an ontology, the smallest that is of any use. Add the seventh only when a real question calls for it. In the drawing, the product is called a unit, and the seventh word is the series: it was the breakdown that made it necessary.

Vendors offer to draw this map for you, in their tool. Get help, but keep the drawing, in a format that others know how to read. To define for you what a customer is, is already, to some extent, to decide for you. A rented ontology is a rented judgment.

## Copy Everything to One Place? {.unnumbered}
One solution seduces by its obviousness: pour all the data into a single reservoir, a "corporate brain." The advantage is real, since an agent that consults ten systems has ten opportunities to fail. But each copy is one more set of data to protect, to update, to erase one day, and its access rights drift gently away from those of the original.

Data sensitivity offers a good criterion. What is public or commonplace is copied. What is sensitive is consulted at the source. What is critical does not move. And do not forget the agents' logs, which contain pieces of everything they have read: to put the data in a safe and their traces with a third party amounts to locking the door while leaving the photocopies on the sidewalk.

## Memory Fades {.unnumbered}
A knowledge base is inaugurated. Six months later, many of its entries are out of date, and the machine recites them with the same aplomb as the others. A false answer accompanied by a source is worse than no answer, because people believe it.

The trouble gets worse when the machine writes the entries itself. Zhu Xiumei and Chen Liuyang, in the *Tsinghua Management Review*, describe the spiral: a well-turned error enters the base, becomes official knowledge there, then feeds the answers that follow.¹⁰ Their remedy is common sense. The check is made on entry, and it is graduated: an expert validates whatever affects a customer, compliance, or strategy; the rest passes more freely.

Our brains met the problem before us. Two neuroscientists, Blake Richards and Paul Frankland, argue that the purpose of memory is not to preserve the past but to help us decide. Forgetting contributes to this, by bringing out the essential.¹¹ A company is not a brain, but the comparison suggests a question rarely found in the specifications: **what should be forgotten, and who decides what will never be forgotten?** A 2023 price must stop being used. A patient's allergy, never, even if the record has lain dormant for ten years.

Nor would a perfect memory be a gift. An American woman, whom researchers referred to by the initials AJ, remembered almost every day of her life since adolescence. She described this continuous recollection as an exhausting burden, and had been an average student.¹² To retain everything is not the same as to know.

Companies are familiar with the same difficulty. In the mid-1980s, Intel held no more than 2% to 3% of the market for memory chips, and only one of its eight plants still produced any. Yet many of its executives continued to see it as a memory company, a conviction that Andy Grove, one of them, compared to a religious dogma.¹³ The plants had forgotten before management did.

Machines forget only if they are asked to. In 2003, the American broker Knight Capital stopped using a function of its trading software, but left it in place. On August 1, 2012, an update was badly installed on one server out of eight, and the old function woke up. In forty-five minutes, it lost more than 460 million dollars.¹⁴ No AI was involved. But an abandoned rule that nobody has removed slumbers in the same way in an agent's memory.

Forgetting is also an obligation. European law forbids keeping personal data longer than necessary, and allows each person, under certain conditions, to ask for them to be erased.¹⁵ On the day a customer exercises that right, will you be able to say everything your agents have retained about them, and where?

We have one advantage over the brain: being able to keep the earlier version, with its date and the reason for the change. To forget a rule is therefore to withdraw it from use, and not from history. Only personal data must be able to disappear for good.

A memory is a garden. Every document has an owner and a review date. Agents can spot contradictions and orphaned entries; it is one of their best jobs. Researchers at Google have shown that small models, provided with knowledge put back in order as the work goes on, sometimes outperformed much larger models that had none.¹⁶ Order makes up for some of the power that is rented. But someone has to settle the matter when two entries contradict each other, and that disagreement is often a discovery.

## The Real Test {.unnumbered}
How do you check that the middle floor belongs to you? With a brutal question. If tomorrow you had to change model, agents, and platform all at once, what would you have left?

If you still have your definitions, your rules, your sources, your reference cases, and the history of your decisions, in a format that someone else can read, that floor is yours. The rest is equipment. European law helps you a little: the Data Act makes it easier to change cloud service provider, and switching charges are due to disappear in January 2027.¹⁷ The law can give you back your files. It cannot give you back a logic you had never written down.

## Third Mastery: Your Knowledge {.unnumbered}
The preceding test is also that of the third question: **is your knowledge written down, and readable without the provider?**

There are two ways to fail. Sometimes the knowledge is not written down, and it leaves with Nadia. Sometimes it is, but in someone else's tool, and it disappears with the contract. The second is the more deceptive, because everything seems to be in order.

The two Chinese authors cited above point to a third, more discreet still. In their eyes, being sovereign over one's knowledge does not consist only in preventing leaks. One must also master the way in which that knowledge is formed, evolves, and is used. Now, a model is not neutral: it retains what seems important to it, and proposes the interpretation that seems reasonable to it.¹⁰ Your entries can therefore remain on your premises, perfectly readable, while their meaning is decided elsewhere. The reference cases of Chapter 8 serve this purpose too: to check that the machine understands your rules as you do.

Of the four masteries, this is the only one that the years make more precious. Models age, tools are thrown away. A well-kept rule, corrected a hundred times, is worth more than on the day it was written.

## What If I'm Wrong? {.unnumbered}
**Models may soon have their own memory.** They already read enormous volumes in one go and retain things from one conversation to the next. Yet giving them everything has not always worked: a 2023 study showed that the models of the time made poor use of what lay in the middle of a long text.¹⁸ Let us suppose this defect corrected.

Another will remain: these memories are bad at forgetting. An agent responsible for medical records succeeded at 13% of tasks when it kept everything, about 2,400 experiences, and at 42% with 250 sorted memories.¹⁹ Another team checked whether assistants notice that a memory is no longer valid. The best managed it 55 times in 100.²⁰ A third looked for cases in which a memory should have been set aside: when the memory contained an opinion of the user's, the models almost always ended up siding with it.²¹

Why build a floor, then? Because someone has to decide what is erased, and that decision is yours. A memory housed with the model's provider is the very definition of renting: you choose neither what stays nor what goes. The better it becomes, the more you will need to think about it.

**This work could turn out to be yet another cathedral.** IT is full of grandiose, empty repositories. Hence the half-dozen words, and the order I propose: a single trade, a single question, a memory just large enough to answer it.

**Small companies have no floors.** That is their good fortune. A well-kept file, a page of definitions, someone in charge: their memory fits into a meeting. Let them hold it before they grow.

## Try This on Monday {.unnumbered}
Choose the question people ask most often in your department. Look for the answer as if you had arrived today. How many places do you open? How many contradict one another? Whom do you end up phoning?

That person is your memory. Take care of them, and start writing.

---

### Notes {.unnumbered}
1. Patrick Lewis et al., "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks," *NeurIPS*, 2020, arXiv 2005.11401.
2. Geoffrey A. Moore, *Systems of Engagement and the Future of Enterprise IT*, AIIM, 2011, from a presentation by Okta, 2013. The division into three floors is an adaptation of it. Both notions are taken up in a 2011 AIIM presentation, which confirms the distinction.
3. Notion Labs, *A New Shape for Work*, 2026. Vendor document: idea taken up, figures set aside.
4. TM Forum, *GB922 Information Framework (SID)*, version 22.0.
5. Michael Nygard, "Documenting Architecture Decisions," Cognitect blog, November 2011.
6. Thomas R. Gruber, "A Translation Approach to Portable Ontology Specifications," *Knowledge Acquisition*, vol. 5, no. 2, 1993, pp. 199-220. Definition summarized.
7. Juan Sequeda, Dean Allemang, and Bryon Jacob, *A Benchmark to Understand the Role of Knowledge Graphs on Large Language Model's Accuracy for Question Answering on Enterprise SQL Databases*, arXiv 2311.07509, 2023. A single model, GPT-4, and a single domain. A 2024 follow-up, whose authors work at data.world, a data catalog vendor, reaches 72.55% by having the queries checked by the ontology (arXiv 2405.11706).
8. Nimisha Asthagiri, post on the failure and usefulness of ontologies, Thoughtworks blog, June 17, 2026. Opinion of a consulting firm.
9. Glen Hart, Martina Johnson, and Catherine Dolbear, "Rabbit: Developing a Control Natural Language for Authoring Ontologies," *ESWC 2008*, Springer, pp. 348-360. The authors work for the agency. Comprehension test with 223 students: 13 sentences out of 31 understood by at least three quarters of them.
10. Zhu Xiumei and Chen Liuyang, article in the *Tsinghua Management Review* (清华管理评论) on the four risks of knowledge management in the age of large models, republished by *Huxiu* on October 27, 2026. In Chinese, read in translation. Conceptual reflection, with no survey of its own.
11. Blake A. Richards and Paul W. Frankland, "The Persistence and Transience of Memory," *Neuron*, vol. 94, no. 6, 2017, pp. 1071-1084. Theoretical framework. The reference, the allergy example, and the remark about the earlier version come from Marie-Ange Lozes, *Comment le cerveau mémorise*, episode 1, November 25, 2026, document provided to the author. On forgetting as a process "indispensable to the proper functioning of memory": Inserm, *Mémoire* dossier, with Francis Eustache, updated on May 13, 2025.
12. Elizabeth S. Parker, Larry Cahill, and James L. McGaugh, "A Case of Unusual Autobiographical Remembering," *Neurocase*, vol. 12, 2006, pp. 35-49. A single case; AJ also said that she found comfort in her memories.
13. Robert A. Burgelman, "Fading Memories: A Process Theory of Strategic Business Exit in Dynamic Environments," *Administrative Science Quarterly*, vol. 39, no. 1, 1994, pp. 24-56 (abstract consulted); Stanford Graduate School of Business, "What Do You Do When Industry Dynamics Fundamentally Change?," June 1996, for the market share; Andrew S. Grove, *Only the Paranoid Survive*, 1996, from excerpts and an online summary. An executive's account of his own decision.
14. Securities and Exchange Commission, *In the Matter of Knight Capital Americas LLC*, October 16, 2013, and press release 2013-222. Knight paid 12 million dollars without admitting or denying the findings. The authority identifies several causes, including the absence of tests, of any review of the deployment, and of any reaction to the alerts: the forgotten code does not explain everything.
15. Regulation (EU) 2016/679 (GDPR), Article 5(1)(e), and Article 17. Erasure has exceptions, notably legal retention obligations.
16. Liyan Tang et al., *WikiSkill: Compiling Agent Experience into Persistent Knowledge for Skill Evolution*, arXiv 2608.27454, August 2026. Preprint from a model provider, on test benches.
17. Regulation (EU) 2023/2854 on data (*Data Act*), Chapter VI; analysis by Thiébaut Devergranne, March 2026. The price of the service until the end of the contract and early termination penalties remain possible (*TechRadar*, 2026). For two services used in parallel, the provider may still pass on the actual cost of data egress (Article 34).
18. Nelson F. Liu et al., "Lost in the Middle: How Language Models Use Long Contexts," *Transactions of the Association for Computational Linguistics*, vol. 12, 2024, arXiv 2307.03172. Result on 2023 models.
19. Zidi Xiong et al., *How Memory Management Impacts LLM Agents*, arXiv 2505.16067, 2025, published at the ACL 2026 conference. Results of the EHRAgent agent: 13.05% with 2,411 memories, 42.34% with 248. Most of the gain comes from sorting on entry (38.5% with 1,012 memories); pruning adds the rest. Sorting on entry compares the answers with the known solution, a rare luxury in business. Small 2024 model; depending on the task, pruning helps less or not at all.
20. Hanxiang Chao et al., *STALE: Can LLM Agents Know When Their Memories Are No Longer Valid?*, arXiv 2605.06527, May 2026. 400 scenarios, 55.2% accuracy for the best model evaluated. Preprint, abstract consulted.
21. Sidharth Pulipaka et al., *PersistBench: When Should Long-Term Memories Be Forgotten by LLMs?*, arXiv 2602.01146, June 2026 version. Eighteen models; median failure rates of 53% and 97%, on cases designed to provoke the error, counted as soon as it occurs in one of three attempts. Anthropic models are among those tested, and fail as well.
