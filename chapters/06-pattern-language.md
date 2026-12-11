# Chapter 6: Pattern Language
*When Knowledge Becomes Software*

## The Handover

*The grocery company’s story runs through Chapters 6–8. Its experiments and figures are illustrative.*

The handover document was eleven pages long, and every line in it was a decision.

*Keep the home-screen layout stable through December. Do not personalize the deals tile for first-time customers. The ranking migration is paused; do not restart it. The recipe feature underperformed; revisit only with a new data source.*

The author had run product at an online grocery company for three years. He wrote the document in his last fortnight and left after a farewell lunch and sincere good wishes. The document was confident and specific, and there was every reason to think he had known what he was doing.

In March the recipe team arrived at the roadmap meeting with a new data source. Someone pulled up the document. Was this the kind of source he meant? The line didn’t say. Neither did the one about December, which had passed; half the room now read it as permanent and the other half as expired. Asking its author worked once. He answered politely from his new job and remembered less than the document did.

The meeting ended without a decision, and so did the next one. The home screen stayed exactly as he had left it, because nobody wanted to be the one who broke a rule they didn’t understand.

The team had years of knowledge between them. What it lacked was a way to keep a decision attached to its reasons, so that someone who had not been in the room could tell when a line had stopped being true.

The company did what companies do and hired another leader, one who brought plenty of reasons with him, most of them worked out somewhere else.

## Feathers

Call him Uncle Jalal, as the team eventually did, partly out of affection and partly because he had a story for every occasion.

He arrived with years of experience from elsewhere, and in his first month he held a roadmap workshop. By lunch the whiteboard was full. Every idea came with a pedigree: a paper from a good conference, a keynote, a system that had worked beautifully somewhere else (several of the somewhere elses were his). He put them on the wall precisely so they could be checked against what this company knew. The room still ranked them by how convincing they sounded, which is how most rooms rank ideas, and his sounded convincing because he had seen them work.

Amotz Zahavi’s handicap principle gives us the peacock: a costly display can signal quality when a weaker animal cannot afford to imitate it.[1](appendix-references.md#ref-06-peacock) The tail is informative only as long as it stays costly enough to remain connected to the quality it advertises. Joseph Henrich argues that humans learn largely by copying the people others defer to, a shortcut that works because deference usually tracks skill.[2](appendix-references.md#ref-06-henrich) It fails when the display travels and the skill stays home.

Human expertise has costly displays too: a doctorate, a list of systems built, ten years of grinding. Jalal’s were genuine, and they certified judgment earned under particular conditions. The ideas on the whiteboard had travelled with the credential and without the customers, catalog, traffic and year that had made them work. Jalal knew this, would own the results, and wanted to hear when his ideas failed, but good intentions could not bring those conditions back.

Twice that afternoon Sam said, half to himself, that the team had tried something like this before. Sam was a principal engineer, central to how the company actually worked and oddly peripheral to how it recorded what it knew. His name appeared in runbooks, people found him when migrations went strange, and he remembered why apparently stupid pieces of the system were still there. He carried what companies politely call tribal knowledge.

He had no paper for the home screen, only a memory of a launch two years earlier and a feeling about how returning customers behaved. Jalal asked why.

Sam started to answer, stopped, and looked back at the board.

“I don’t know. You see it after a while.”

Michael Polanyi wrote the sentence for him: we can know more than we can tell.[3](appendix-references.md#ref-06-polanyi)

He also had one idea of his own, which went up on the smallest note: a reminder telling customers when their usual delivery slot was about to fill. Jalal kept both the warning and the reminder on the board.

Everyone respected Sam, but respect gave the company no way to carry what he knew. So the room held two kinds of knowledge with opposite defects. Jalal’s was wide and had lost its conditions on the way in. Sam’s was narrow and had kept its conditions, but could not leave his head. Within a year several of the most convincing ideas on the whiteboard would fade.

## Wins That Vanish

The team did what a good team does with imported ideas and tested them.

The dashboard said yes. The home-screen redesign, Jalal’s favorite idea from the workshop, won by four percent on basket size. A recipe carousel and a personalized deals tile won too. Each test ran for two weeks, each came back green, and the team shipped all three.

A fortnight after launch the redesign’s gain was gone. The feature was still live; the numbers had simply drifted back to where they had been before. Then the carousel’s gain went the same way, and then the deals tile’s.

At the quarterly review the slide still said four percent while the live number was flat, and the head of product asked the reasonable question of what had happened.

Jalal offered a hypothesis. Perhaps it was seasonality: the experiment had ended just before the school holidays, and grocery baskets look different when children are at home. It was a good hypothesis, grounded in a real calendar and real experience, and the most scientific word in it was *maybe*.

The experiment record had nowhere to keep the *maybe*. It did not note which assumption the holiday story depended on, what observation would distinguish it from another explanation, or when the explanation should be withdrawn. Repeated often enough, a plausible hypothesis could become an accepted explanation without adding a gram of evidence.

Every fade produced another reasonable hypothesis: school holidays, the end of a promotion, a competitor’s discount week. Each cited a real event and came from someone who knew the business, and none predicted the next fade.

Imre Lakatos, who in Chapter 5 counseled patience with anomalies, also gave a test for when patience has run out.[4](appendix-references.md#ref-06-lakatos) A research program protects its core with auxiliary hypotheses, and the patches tell you whether the program is healthy. In a progressive program, a revision predicts something new that then holds up. In a degenerating one, each revision explains the failure already observed and predicts nothing further. The team’s explanations were degenerating, and they had no record that would have shown it.

Everyone in that room was in favor of evidence. That made the problem harder to see. It looked like rigor: a dashboard, a confidence interval, an experienced hypothesis whose question mark had dropped away somewhere between meetings. The tests kept producing evidence, but the archive kept only the verdicts and lost the beliefs those verdicts were supposed to change.

## Two in the Morning

The same company had another side, and it worked.

At ten past two one morning, checkout in one city stops accepting orders. The engineer on call, Ines, has been on the checkout team for five weeks. The runbook on her second screen is admirably clear until the line where it stops being clear:

> Start with the dependency graph, unless the spike began exactly at deployment. If only one city is affected, check the traffic split before touching the database. And if it started after Tuesday’s migration, ask Sam. There is a thing with the old serializer.

It started after Tuesday’s migration. Sam is on a beach in Portugal with his phone in a drawer, which is exactly where he deserves to be.

Ines also has the company’s agent, which has read the wiki, the runbooks, three years of postmortems and the predecessor’s handover. She asks it what is wrong. Within seconds it produces a diagnosis with headings, three citations and a confident recommendation to check the database connection pool. It reads like the work of a senior engineer who has seen this before. It is wrong, and nothing in its tone says so.

So there was a third knower in the building. The agent had every word the company had written and none of the reasons that had stayed in people’s heads, and it could produce the display of expertise almost for free. Zahavi’s condition had collapsed.

What saves Ines is a dashboard. Within a minute it shows that the connection pool is healthy, and she moves on. The runbook walks her through the dependency graph and the traffic split. The rollback she uses is rehearsed every month, and the previous week’s load test tells her the other cities can absorb the shifted traffic. By four the city is taking orders again, although the rollback has restored service without explaining the failure.

Engineering knowledge is reliable for a dull reason: it is checked constantly, and the checks answer fast. Netflix built Chaos Monkey to switch off production servers during working hours so engineers would discover hidden assumptions while they were awake to fix them.[5](appendix-references.md#ref-06-chaos-monkey) An impressive design that breaks under load still fails the load test on Thursday.

The checks have a blind spot. The serializer fails rarely, and a failure that comes once a year produces one piece of feedback a year; knowledge fed that slowly stays in the head of whoever happened to be there. *Ask Sam* preserved the dependency and did nothing for Ines at two in the morning. What she needed was what Sam looks for, why he looks there, and when that suspicion is a waste of time. The product side lived in the same blind spot. The agent’s database diagnosis lasted about a minute against the dashboard; the holiday story, with nothing to check it against, could last indefinitely.

The next morning Ines opens a new document to write up the night and discovers that *why* is much harder to write down than *what*. The company had plenty of knowledge, in several forms. None of them could outlive the person who learned it and still be corrected when it stopped being true.

An architect had already designed one that could, for buildings.

## Light on Two Sides

Pattern 159 is called Light on Two Sides of Every Room. It says that when people have a choice, they drift toward rooms with windows on two walls and leave the one-window rooms empty. Light from a single side glares. It flattens the faces across the table, so you cannot read them. Think of the rooms you have loved and count their windows.

Pattern 180 says everybody loves a window seat. Pattern 167 says a balcony less than six feet deep will hardly ever be used, because nobody can pull a chair up to a table on it. You have seen those balconies. They hold a bicycle and a dead plant. Pattern 203 is Child Caves: children love tiny, cave-like places, so build them some. The last one, 253, is Things from Your Life: put on your walls what matters to you and ignore what a decorator says belongs there.

There are 253 of them, from how the world should be divided into regions down to the photographs above your desk. Christopher Alexander and five colleagues at Berkeley published the book in 1977.[6](appendix-references.md#ref-06-alexander) It runs past eleven hundred pages on Bible paper.

Reading it is a strange experience. Somewhere in the middle of it I caught myself asking: why am I suddenly emotionally invested in the width of a balcony? You keep recognizing things you have always known and never said. Alexander believed that some places are alive and some are dead, that everybody can feel the difference, and that the difference has no adequate name. He had trained as a mathematician at Cambridge, and he went after the unnameable quality the way a mathematician would. He broke it into problems small enough to state, and he stated them so that they could be wrong.

Every pattern begins with a name you can say in a meeting. It places the problem inside the larger patterns it helps complete, states the forces pulling against each other, and arrives at the word Therefore, followed by the arrangement that resolves them. Links to smaller patterns show how to complete it. It was hypertext in 1977.

The part Uncle Jalal’s workshop ideas had lost is the opening, where Alexander says which larger arrangement a pattern belongs to and which forces it answers. A six-foot balcony is right on a street-facing flat where people want to sit outside, and nobody is recommending one for a warehouse. The context is what lets a pattern say where it stops applying.

And every pattern carries a confidence mark. Two asterisks mean the authors believe they have stated a true invariant. One means they have made progress and expect a better answer. None means they offer one possible solution without claiming to have found what all successful solutions share. They say outright that the patterns are hypotheses. You can test Light on Two Sides by walking through an office at four in the afternoon and seeing where people are.

Ines’s write-up from the night at checkout was all Therefore: roll back, then ask Sam. Alexander’s form would have asked her for the rest. Which larger arrangement did it belong to? The migration runbook. Which forces pulled against each other? A rollback that brings a city back in minutes, and a failure that will return because the rollback explained nothing. How sure was she? No asterisks yet. She had seen it once.

He meant it politically, too. The language was supposed to take design away from professionals and hand it back to the people who would live in the rooms. A family with the book could lay out its own house and argue with the architect in the architect’s terms.

That is a pattern language: builders’ knowledge, the kind Sam carries, written down as connected proposals whose context and reasons are open to question.

From here on I borrow Alexander’s asterisks to mark my confidence that each proposed arrangement can resolve the problem described: two for a well-supported practice, one for a promising proposal that needs further testing, and no asterisk (an unmarked Therefore) where its adequacy remains an open question. The marks judge the arrangements. They do not claim that an agent institution has implemented them successfully.

## Names Travel Faster Than Reasons

Programmers took to Alexander faster than architects did. In 1987 Kent Beck and Ward Cunningham wrote five small interface patterns for a group at Tektronix.[7](appendix-references.md#ref-06-beck) Seven years later *Design Patterns* gave programmers twenty-three named arrangements for object-oriented code, with Alexander quoted in its opening pages.[8](appendix-references.md#ref-06-gof) In 1995 Cunningham needed somewhere for programmers to collect and edit patterns together, so he wrote a small program that let any reader change any page. He called it WikiWikiWeb.[9](appendix-references.md#ref-06-wiki) The wiki was invented to hold a pattern language.

Even here, the name travelled faster than the reasons. You could say Singleton in a meeting without bringing along the contexts and trade-offs the books still described. In use a pattern could become a feather: something good engineers were seen to use. Codebases filled with factories that built one kind of object and singletons guarding nothing.

In 1996 the programmers invited Alexander to give the keynote at their largest conference. He was gracious, a little bemused to find himself famous in a field he did not work in, and unsure they had taken what mattered. He asked whether their patterns made something better for the people who live in it, and whether they generated a coherent whole from the parts. He suspected they had mostly adopted a format for trading ideas.[10](appendix-references.md#ref-06-alexander96) Engineering had a partial defense he did not mention. When a feathered pattern broke something, a test usually said so.

The singleton guarding nothing and the holiday story are the same kind of object.

Harry Frankfurt distinguished the liar, who hides the truth, from the bullshitter, who does not care about it.[11](appendix-references.md#ref-06-frankfurt) Michael Townsen Hicks and colleagues have argued that language models are bullshitters in exactly his sense.[12](appendix-references.md#ref-06-hicks) My target is different: not a kind of speaker, human or machine, but a kind of idea. I call it **high-functioning bullshit**: an idea, explanation or practice that still carries the signals of expertise after losing the live connection to the assumptions that made it true. It can be sincerely believed. It can even once have been true. I have produced ideas like that myself, more than once.

I have been circling it since Chapter 1: the jacket conclusion that acquired documentation and colleagues, the cathedral on a shopping cart, the epistemologically flat channel where a rumor and a replicated result arrive in the same polished English. Now it has a name, and I will keep using it.

The predecessor’s handover could become full of it without anyone adding a word: every line sincere when written, every reason gradually falling away. So could the holiday story. So could the agent’s diagnosis at two in the morning, with the further distinction that it had no author who could ever come to doubt it.

High-functioning bullshit is an enemy of science precisely because it does not look like an enemy.

Karl Popper argued that an empirical claim earns its standing by risking refutation and surviving.[13](appendix-references.md#ref-06-popper) A modern engineering organization is a Popperian machine that runs thousands of attempted refutations a day. Alexander’s form gives builders’ knowledge a way to take the same risk. A pattern that names its context, states its forces and marks its confidence has said where it can be wrong. Strip those parts away and the name keeps its authority while losing every handle by which it can lose an argument.

That is the difference between a pattern and a feather.

## A Reader That Can Act

Alexander’s patterns and the programmers’ patterns both had a human reader. The company’s next pattern would be read by a machine with tools.

People had tried to give written knowledge to machines before. In 1977, the year of Alexander’s book, Edward Feigenbaum named the attempt knowledge engineering and found its hardest part in the expert: getting the knowledge out, then maintaining the exceptions the expert eventually admitted to.[14](appendix-references.md#ref-06-feigenbaum) Expert systems spent years interviewing people like Sam.

What changed is that natural language itself can now instruct the machine, Karpathy’s Software 3.0.[15](appendix-references.md#ref-06-karpathy) The machine doing the work can read a pattern, follow its Therefore and consult the reasons behind it without every qualification first being translated into logic.

Agent skills give the arrangement a container with much of Alexander’s anatomy.[16](appendix-references.md#ref-06-skills) A short description says when the skill applies: the context. When selected, it supplies instructions, scripts and examples: the Therefore. References to other skills serve as links to smaller patterns. Retrieval does what Alexander’s reader did when following links from the neighborhood to the window seat.

Voyager, a Minecraft agent, built a narrow version of such a library in 2023: executable skills, indexed by description, without the reasons.[17](appendix-references.md#ref-06-voyager) Its world also supplied something the grocery company lacked: Minecraft tells you quickly whether the pickaxe exists.

Calling a natural-language pattern executable hides the reader: the same words can produce different actions in different models. A pattern written for an agent is still a hypothesis, now with a reader that can act on it at two in the morning. Nothing in the skill format forces the writer to include the reasons or the reader to respect them.

What must a pattern carry when its reader can act on it, and what keeps that pattern connected to reality when reality answers slowly?

## Locate the Failure

Jalal did not wait for the next quarterly review. He asked Sam to work on the fades with him, which surprised several people, including Sam.

They put the three fades in one room. Jalal put the holidays back on the board as one hypothesis. Marketing added the promotion calendar. An analyst pointed out that the carousel release had also changed the event logging. Someone else noticed that in the carousel test the two arms did not contain the numbers of users the design said they should.

Chapter 5 gave this failure a name through Duhem and Boyle’s pump: a failed prediction indicts the whole bundle and does not tell you which part to blame.[18](appendix-references.md#ref-06-quine)

People who run experiments for a living have a reflex about results like these. They call it Twyman’s law: any figure that looks interesting or different is usually wrong.[19](appendix-references.md#ref-06-twyman) A sample-ratio mismatch means something upstream is broken, and the platform should refuse to show the scorecard until somebody finds it.

So they started there, then gave every remaining suspicion a probe. Each story predicted a different shape. Holidays predicted a drop when schools closed. A promotion predicted a drop when it ended. A logging change predicted a step in raw event counts. And one story nobody had told predicted something else: returning customers react strongly to anything new on the screen they open every week and then drift back, while first-time visitors, who have nothing to compare it with, move less.

The archive had kept verdicts, but the warehouse had kept the events. Jalal asked the agent to pull the weeks after launch for every visible home-screen change shipped in three years. There were forty, and nobody had put them side by side because each experiment had been closed when its scorecard turned green. The agent did it in an afternoon. This time it was asked for curves rather than opinions, and curves can be checked.

The probes took a week. In the carousel test, one app version sent part of the treatment arm through a redirect that dropped users before logging began; once the arms were repaired, most of that gain disappeared. The other two fades had the same shape, and so did most of the forty. Returning customers spiked in the first days and decayed over about three weeks, whatever the calendar said. First-time visitors barely moved. The returning-customer curves bent before the holidays began.

The customers had been reacting to novelty. Experimenters have names for this, novelty and primacy effects, and long-standing advice about them.[20](appendix-references.md#ref-06-kohavi) Jalal had read the advice. Knowing the name had not told him where it would bite. His first hypothesis had been reasonable and wrong.

Sam said he had known for years that the screen did something like this. Then he added that he had not known why, how long it lasted, or that it barely touched new customers. His local pattern had been right for years and had never been tested, which is a dangerous way to be right.

\*\* Therefore: when a result fails, trace the assumptions it used and design probes that distinguish the possible failures.

## Say What the Result Would Mean

In every one of those tests the count had been correct. What failed was the meaning attached to it, and other teams have met that failure in a sharper form.

At Bing, a treatment had a bug, and the bug made search results worse. People could not find what they wanted, so they searched again and again. Queries per user went up by over ten percent. With poorer results on the page, advertisements looked comparatively relevant, and people clicked them. Revenue per user went up by over thirty percent. Two headline numbers were celebrating an experience that had been degraded.[20](appendix-references.md#ref-06-kohavi)

More queries meant more engagement only if a query was a unit of interest. Set beside sessions and completed tasks, it becomes a unit of effort: seven queries can be worse than two if five were spent recovering from a bad result. Time changes meaning the same way. An item added to a basket in the first week of a new home screen sits beside curiosity. An item added in the third month sits beside habit.

A rising number on a well-built dashboard is about the most scientific-looking object a business can produce, and nothing about its appearance tells you what it means.

The next home-screen change was Jalal’s own: a new layout for weekly staples. It came back in the familiar shape, with a strong early gain.

Every experimentation team knows the meeting that usually follows. The headline metric is flat, a secondary one is up, and within the hour the secondary metric turns out to be what the experiment was really about. Nobody is lying. The hypothesis has been fitted to the result.

So before the later weeks came in, Jalal and Sam wrote down what the competing explanations predicted. If the gain was lasting, returning customers would hold their new behavior. If it was novelty, their curve would bend back while first-time visitors stayed flatter. They also wrote down what basket size was being taken to mean, and over what period.

Ines read the record before the review.

“Where does it say what would make you stop believing this?”

They added the answer. Reality still refuses clean verdicts: a noisy curve can weaken an explanation without killing it. But the claim had finally named the observation capable of making it lose.

Jalal changed the review rule. No visible home-screen launch would be approved until its committed predictions had been checked, and he kept the authority to override the gate himself.

\*\* Therefore: before the result arrives, write down what the number is taken to mean, over what period, and what would count against the claim. Keep the revision history.

## The First Skill

The probes had needed a week of archaeology because no record said what each launch decision rested on. Jalal wanted the next reviewer, human or not, to start where they had finished.

He asked the agent to draft the lesson as a skill from the forty curves, the probe results, the meeting notes and the committed predictions.

It took four minutes.

The draft was fluent, well formatted and plausible. It had a context, a problem, a Therefore and a tidy list of risks. It said gains on the home screen fade, and it listed the carousel among its supporting cases.

Sam struck the carousel out. Its gain had come from a redirect that dropped users before logging, not from customers losing interest. A pattern that counted a logging bug as evidence of novelty would teach the next reader to stop looking for logging bugs. He narrowed “the home screen” to changes returning customers could see.

The draft already carried the refutation condition from the experiment record. Ines added what it still lacked: a link to locate-the-failure. Her runbook had taught her what happens when an instruction has no route elsewhere. “Ask Sam” had been a dead end disguised as guidance.

Jalal added the confidence mark.

That exchange is the new shape of Feigenbaum’s bottleneck. An agent can read hundreds of experiment records, launch notes, postmortems and chat threads and propose patterns nobody wrote down. Getting knowledge out has become cheap. Deciding which extracted lessons are true, where they apply and when to retire them has not.

A detached explanation once needed a person to keep repeating it. The machine version can persist, travel and act with nobody behind it at all.

That is how high-functioning bullshit becomes infrastructure.

The version that went into the team’s skill library read:

```yaml
id: wins-that-fade
confidence: provisional; tested on visible home-screen changes
context: A visible home-screen or layout change reports an early gain.
problem: Returning customers may react to what is new, so an early gain can be mistaken for a lasting preference.
therefore:
  - State what the early metric is being taken to mean, and over what period.
  - Compare returning and first-time customers.
  - Commit the curve each explanation predicts before reading the later result.
would_be_wrong_if: returning customers hold the gain on a visible change
documented_cases: [home_redesign, deals_tile, historical_visible_changes_40]
excluded_cases: {carousel: logging defect, see locate-the-failure}
validation_cases_needed: [lasting_gain, faded_gain, outside_scope, insufficient_evidence]
part_of: review-an-experiment
may_call: locate-the-failure
```

A pattern can mix content that needs different kinds of support. “Returning customers on this screen react to novelty” is a claim about the world. “Compare cohorts before spending more traffic” is a recommendation about effort. “Do not alter a live experiment to rescue its result” is an authority boundary. A successful test of the first does not justify the other two automatically.

Examples carry what rules cannot. I wrote an editing brief for this book after explaining the same corrections to successive agents, and one instruction was “preserve the wandering,” which is nearly useless to a reader who has never seen the movement I mean. A before-and-after passage teaches it where the rule never did. The examples also carry my taste into the next session, along with my blind spots. Preserving my judgment and preserving my mistakes use the same file format.

\* Therefore: write the lesson as a pattern, with its context, its cases, what would make it wrong, and links to the patterns it serves and calls.

## Ask Sam

A few weeks after the first skill went into the library, Ines went back to Sam for the why. He began the way he had begun at the workshop, with *you see it after a while*, and she did what the first skill had taught the team to do. She asked for the cases. When had the serializer been the culprit, and when had he suspected it and been wrong?

That question took longer than the night itself. Sam remembered the incidents easily and the reasons with effort. Twice, it turned out, the suspicion had been wrong. He had never written those down, because nobody keeps a record of their instinct’s misses.

They wrote serializer-suspicion together: what Sam looks for, why he looks there, the two times the suspicion was wrong, and who had disagreed. The runbook line that had read *ask Sam* now pointed to the file.

It was not Sam. It was slower than Sam on a good day and much faster than Sam on a beach. It could not see what Sam would see after a while. But it said where it stopped applying, and it could lose an argument.

Alexander wanted the family to be able to argue with the architect.

Now the next worker can argue with Sam, even while Sam is on holiday.

More and more often, the next worker was an agent. It would read both files at the start of every session, remember nothing else, and believe them.
