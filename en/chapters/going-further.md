# Going Further. The Missing Foundation {.unnumbered}
*The facts in these pages date from the end of 2026 and will age quickly; they will be revised with each update.*

The conclusion stopped at your company's door. These pages ask the next question, which reaches beyond it: what does a company that has done everything right still depend on?

You still rent certain models, those whose loss would inconvenience you without stopping you. For the rest, you have a fallback on your premises. Now go down one more floor. What does this fallback run on? The model may be French. The processors are American, and etched in Taiwan. You have gained time, and that time is precious: an installed machine does not switch off because an administration changes its mind. But one day it will have to be replaced.

No company will solve this problem alone; it is a continent's problem. Keeping a fallback on your premises and renting the rest, which this book calls hybrid, is the right answer for today. It must not become a way of settling into dependence. The goal has a name: a complete European stack, that is, all the layers an AI needs in order to run, from electricity to the model.

The subject deserves a whole book, and I am working on it. It will be about the "AI factory," the plant where artificial intelligence is made and operated, and it will be written for chief information officers. It will deal with hardware, software, and geopolitics. The pages that follow keep to what an executive needs to know about it.

## Five Floors, Five States of Progress {.unnumbered}
| Floor | What exists or is being prepared | What is still missing |
|---|---|---|
| **Energy** | France exported about 100 terawatt-hours in 2025, and its electricity is 95% carbon-free.¹ | Raw materials, uranium and critical metals, almost all of them imported. And grid connection: more than 200 industrial projects of all kinds are waiting for a high-voltage link.¹ |
| **Data centers** | A European call for tenders for up to seven "gigafactories," with up to 10 billion euros of public money.² A Mistral site in service near Paris.³ | Time. Bids are due on December 30, 2026, and February 4, 2027, after a postponement.² |
| **Hardware** | A first server combining a processor from SiPearl and an accelerator from Axelera, announced in December 2026.⁴ | Power and manufacturing. The processor is etched in Taiwan.⁵ |
| **Cloud** | Qualified offerings in France, and a proposed regulation that would rank services on four levels of sovereignty.⁶ | The market. European providers' share went from about 29% in 2017 to 15% in 2022.⁷ The regulation has not been passed. |
| **Models** | Open-weight models from Mistral, among the best in their category (Chapter 17). | The number of players: the floor rests mainly on one company. The initial training of the most recent models was carried out with Nvidia.⁸ |

Read from top to bottom, this table has the shape of a hollow. Europe is better placed at both ends, energy and models, than in the middle, where hardware above all makes it fragile. Mistral's site shows this well: it is in France, a French company operates it, and its processors come from Nvidia. Yet the same company has pretrained, near Paris, a model with a trillion parameters.⁹ The brick that was hardest to imagine therefore already exists.

Better placed does not mean safe. Across all forms of energy, the Union imports 57% of what it consumes.¹⁰ Its electricity is in a better position, but producing power is not the same as owning what it takes to produce it. In 2025, the natural uranium delivered to its plants came entirely from abroad, nearly three quarters of it from Canada, Kazakhstan, and Russia.¹¹ Wind and sun are not imported; the metals in wind turbines, batteries, and grids are. For ten critical raw materials, Europe's dependence is total, and rare earths are refined mostly in China.¹²

Beneath the first floor, then, there is a basement, and Europe owns only a small part of it. It can at least build up reserves there. Its power companies keep enough uranium to reload their reactors more than three times on average: that is a fallback, in the sense this book gives the word. It does not abolish dependence; it buys the time to decide.

**A stack is only as sovereign as its weakest floor.** A European cloud filled with foreign chips protects your data from foreign curiosity. It does not protect your ability to produce.

## Where to Start: Hardware {.unnumbered}
In this table, the weakest floor is also the one on which the others depend. Without processors, a data center is an empty building, a cloud has nothing to rent out, and a model does not run. Whoever sells the chips therefore keeps a hold on everything built above them.

Does that mean making processors in Europe as powerful as Nvidia's? Not to begin with, because two uses are often confused. *Training* a very large model takes thousands of processors, among the most powerful in the world. *Using* a model that has already been trained takes far fewer, especially if it is medium-sized. Now, it is this second use that a company lives on: sorting, comparing, checking, drafting. A medium-sized model is often enough, if the company brings it its own knowledge.

European companies know how to design more frugal chips for that use. **Europe should therefore begin with the chips that run models, before those that train them.** This is a bet, and it may be lost. The servers announced do not yet have any published independent measurements that I know of. And designing a chip is not manufacturing it: as long as it is etched in Taiwan, half the road remains to be traveled.

## What a Company Can Do {.unnumbered}
A stack is born of orders, not of speeches. Five moves are within the reach of a large company, and often of a medium-sized one.

1. **Draw up the map of its five floors.** For each one: who supplies it, with what materials, under what law, and how long would you last without it?
2. **Reserve one real use for European hardware and models.** Just one, measured with your own cases, published even if it disappoints.
3. **Write its applications so that floors can be changed.** Software that works on only one brand of chip has already chosen for you.
4. **Buy together.** A fallback shared among companies in the same industry costs each of them less, and gives the supplier a reason to exist.
5. **Pay the difference, and name it.** A sovereignty premium is insurance. It must have an amount, an owner, and a review date, otherwise it becomes a subsidy or an excuse.

These moves do not protect you alone. Chapter 4 described a risk that no company sees from its own office: everyone rents from the same provider, and fails, obeys, or is wrong at the same time. You cannot reduce it alone, but each of us can stop making it worse. Companies that keep their rules, their cases, and their memory are not all wrong in the same way. **Diversity of judgment is a common good, and it is made one house at a time.**

## What If I'm Wrong? {.unnumbered}
The complete stack may never see the light of day. Europe has already announced digital ambitions that got lost in committees, and a call for tenders whose two lots have been postponed is not a factory. Even once completed, it will depend on minerals, machines, and talent from elsewhere.

That is why nothing in this book rests on its success. Your rules, your memory, your judgment, and your teams will serve you on any stack. If Europe builds its own, you will be ready to use it. If it fails, you will be among those who still know how to decide.

A company's intelligence is written down, exercised, and passed on. So is a continent's.

---

### Notes {.unnumbered}
1. RTE, *Réussir l'électrification de la France*, July 3, 2026. The 200 projects include data centers, hydrogen, and heavy industry.
2. European Commission, press release IP/26/1708, July 30, 2026; EuroHPC, call for tenders page, consulted in December 2026. The hardware announcements concern AMD, Nvidia, and Qualcomm in particular.
3. Epoch AI, "Mistral Bruyères-le-Châtel" entry, November 27, 2026: about 31 megawatts of computing power, Nvidia processors. Estimate from satellite images and public sources.
4. SiPearl and Axelera AI, press release of December 3, 2026. Commercial announcement.
5. Jon Peddie Research, *Europe builds its own AI server*, 2026. The place where Axelera's accelerator is manufactured is not specified there.
6. European Commission, proposal for a *Cloud and AI Development Act*, COM(2026) 502, June 3, 2026, under examination in the European Parliament.
7. European Commission estimate, cited by Covington, June 11, 2026.
8. *SiliconANGLE*, December 17, 2026. Large companies must also sign a license agreement: see Chapter 17.
9. Mistral AI, *Mistral Large 4*, technical report, 2026: pretraining on 3,840 Nvidia GB200 processors, in a Mistral data center near Paris, which the report does not name. Weights published on October 29, 2026.
10. Eurostat, March 18, 2026: energy dependency rate of the Union, all forms of energy combined, in 2024.
11. Euratom Supply Agency, market observatory, 2025 data: Canada 36.7%, Kazakhstan 20.3%, Russia 16%, no deliveries of European origin. Inventories cover more than three reactor reloads on average.
12. European Court of Auditors, *Critical raw materials for the energy transition*, Special Report 04/2026, February 2026. The Court considers the available data unreliable: these orders of magnitude should therefore be handled with care.
