# Chapter 11: Fluent Autonomy

*When the Architecture Gets Out of the Way*

Early in writing this book I opened an agent and typed:

> This chapter still feels like LLM writing.

That was all. I did not say which earlier chapters to read, which edits I had already rejected, whether to research anything, or how to tell a useful correction from another round of respectable prose sanding. I certainly did not draw a graph with boxes labelled `RESEARCHER`, `CRITIC`, `VOICE CHECKER` and `HUMAN APPROVAL`. I have done enough architecture diagrams for one lifetime.

What came back was worse than what I had sent. The agent removed everything that looked like a machine had written it, which turned out to mean every wandering sentence, every joke that took a paragraph to arrive, and every claim I had made without apologizing for it in the next line. The chapter came back cleaner and dead. That was not the agent’s fault. It had my one sentence, a general idea of good prose, and no memory of a single correction I had already made.

This chapter asks what it would take for one sentence like that to be enough.

## Scaffolding

By the later drafts I had built a small institution around that sentence.

One model read both versions of a chapter in full, under a written brief: protect the wandering, keep any joke that carries an argument, quote the exact passage that feels synthetic and say why, and never reward a revision just because it is cleaner. Other readers were kept ignorant of the manuscript’s history on purpose, because a critic who remembers the last ten edits has reasons to approve the eleventh that have nothing to do with the prose. Some lines were protected. One pass was allowed only to delete, because the failure it was fixing was made of additions.

The readers were often right. When they were not, I refused them. They wanted the schema table in the pattern-language chapter gone; I kept it because that chapter needed one concrete artifact. They wanted a nine-clause sentence dismantled; it stayed.

None of it ran by itself. The worst case was a chapter whose opening history was supposed to stay, and the reason was written down where any pass could read it. A later pass cut it anyway. I put it back by hand.

Every piece of that institution was a repair for a failure I had already suffered, which is how the sixteen Claudes in the compiler project got their harness. It was slow. Every request went through a brief, two kinds of reader, a list of protected lines and me. It worked, and I did not want to live in it. The refusal should remain mine. Remembering why I refused should not depend on my being there to refuse again.

## Distillation

Network design has a trick for this. In 2021 a paper subtitled *Making VGG-style ConvNets Great Again* showed that a plain stack of three-by-three convolutions, one of the oldest designs in the field, could hold its own against architectures found by expensive search, and run faster on real hardware.[1](appendix-references.md#ref-11-repvgg) The interesting part is how it got plain. During training, each block has three branches side by side: a three-by-three convolution, a one-by-one convolution and a shortcut that passes its input straight through. The branches make the network easier to train. When training ends, a little linear algebra folds all three into a single three-by-three convolution that computes exactly the same function. The authors call this structural re-parameterization. The network you deploy is plain and fast. The network that learned was not.

AlphaGo Zero did a looser version. Every move it played in training came out of a tree search that looked ahead through many positions, and then the network was trained to predict what the search had chosen. Round by round, more of what the search knew moved into the network’s intuition.[2](appendix-references.md#ref-11-alphagozero) Science has its own version, which Chris Olah and Shan Carter also called distillation: the textbook or diagram that lets a newcomer skip three years of someone else’s climb.[3](appendix-references.md#ref-11-distill) And Sam was a distillation of another kind. Years of incidents, migrations and launches went into him, and what came out was “You see it after a while.”

That is what I want behind my one sentence: a system that has learned my preferences and also how to organize itself around them. A typo needs a style sheet and nobody’s attention, least of all mine. My chapter needs the record of what I refused, readers who do not know its history and a reason for every cut. An invoice needs almost no intelligence and my signature. **Fluent autonomy**, as I mean it, is a system that forms the institution a request needs, behind an interface small enough to talk to, and takes it down when the work is done.

## Ten Days in Thirty-Six Minutes

I saw the fold happen once, by accident, in the company of agents I describe in the next chapter.

That company had spent ten days building itself: floors, meeting rooms, a cost alarm, a reorg, and dozens of roles with written job descriptions, among them a fact-checker, a learner evaluator, a head of product and a release manager. Then it was benchmarked against one strong agent holding the whole task, on the same machine, with the same model and the same three lesson briefs. The single agent got the company’s rules and its role definitions, and no colleagues.

It asked me nothing. It started separate sessions from the company’s own job descriptions, ten in all, told them not to read its build notes, committed their verdicts and carried on. It finished in thirty-six and a half minutes. The company’s pipeline took ninety-eight, more than half of it waiting, once for thirty-one minutes on my approval of its budget. Blind reviewers accepted all three of the single agent’s lessons and rejected one of the pipeline’s.

Ten days of the company had been folded into files one agent could run: an institution formed for one request, behind one session, and gone when the work was finished. It was the nearest thing to fluent autonomy I saw all month.

My editing institution never folded like that; it still needed me in the room. The company’s had, at least for three small lessons. What the fold gave up was enforcement: nothing but its own good sense stopped the single agent from briefing its checkers badly. Three small lessons are a small test, and the worst defects that month were caught by checks held outside the team that made them.

## The Interface Moves Up

Most of what I want from these systems arrives the way my sentence did: a feeling about a chapter, left for the system to work out, the way I would talk to a good editor. This argument feels wrong. I think this customer is stuck. Each one opens a small investigation, and nobody can say in advance what shape it will take.

Ordinary software needs the shape of the work in advance. Someone decides the fields, the buttons and the states a workflow may enter, and the user’s intention has to fit through them. That predictability is valuable. It is also why so many forms ask for things nobody in the company can still explain. A fluent system can build some of the shape after it sees the intention. For my editing request, the best answer may not be a chat reply at all. It may be the old paragraph and the new one side by side, with the correction that justified each change in the margin, so I can accept three and refuse one in thirty seconds.

Bureaucracy sounds like an insult until you need it. In its useful form it is accumulated coordination: roles, review boundaries, logs and escalation paths that exist because some work goes wrong when everybody improvises. Its usual failure is that it never comes down. A six-person review designed for a dangerous database migration ends up guarding a typo fix on a help page, because nobody told the workflow the risk had changed.

Not every request deserves the same amount of me. Rename two hundred temporary files according to a convention we have used every week for a year? Please do not wake me. Send €200,000 to an account we have never seen because an email said “urgent”? I suddenly enjoy friction. Editing sits in between. I do not want to approve every comma. I do want to be asked before a sentence gets an apology attached to it.

## The Second Coffee Test

The first coffee test was whether I could leave. The evaluator stayed behind, I went for coffee, and the question was whether anything good happened while I was gone.

Most work does not let me leave, because I am part of the evaluator. Nobody else can tell the agent whether a joke is carrying an argument or just sitting in the paragraph looking pleased with itself. So fluent autonomy needs a second test, and it is less glamorous than the first:

*Can I stop repeating myself?*

It is embarrassingly measurable. Count how often a correction I have already made has to be made again, and how many refused edits come back wearing a different sentence. Add the minutes at the start of each session spent explaining things the system has already written down. In circle packing the scores ran from 2.26 to 2.636. Here the unit is closer to the sigh.

The evaluator changes. I learn too, and a correction I made in March may be one I would reject in September. A fluent system has to tell a durable preference from a bad afternoon, which is exactly the distinction I am worst at making about myself.

## The Weights Will Eat It

Richard Sutton, who helped teach machines to learn from consequences, wrote a short essay called “The Bitter Lesson”: across seventy years of AI research, general methods that scale with computation have beaten methods that build in what we think we know.[4](appendix-references.md#ref-11-bitter) On his reading, scaffolding is what we build while we wait.

For a long time I read that as the strongest objection to this book, and my own evidence is on his side. I deleted my circle-packing framework because the agent no longer needed it. I now read it as the middle of the argument. Of course the weights eat the scaffolding. That is what distillation is for. The search moves into the network, the harness moves into the model, the editing brief becomes a preference the system no longer has to be told. Most of the scaffolds in this book are meals waiting to be eaten, and they should be.

Look at what I did not delete, though. The evaluator stayed. The coffee test worked because the evaluator did not have to believe the agent’s account of the packing. More compute can improve both solver and judge; it cannot turn the solver’s assurance into independent evidence. What is worth defending is a check the solver did not choose. Put that check inside the model and it becomes one more of the model’s opinions.

Some of the checking may move inside anyway, and then we are back to building instruments to find out whether the inside deserves trust. If a system someday certifies its own open-ended work, with no external check and no preserved disagreement, and the certification holds up when somebody else looks, I am wrong. I would like to read that paper. I would also like to know who reviewed it.

## What the Fold Forgets

RepVGG’s fold is exact. The plain network computes the same function as the branched one, so the branches can be thrown away. Nothing about my editing institution folds that cleanly.

The reasons go first. The history I put back by hand had a written reason for staying, and the reason was on disk. The pass that cut it had learned what I usually want and had not consulted why I wanted this. Sam’s last line in the serializer pattern failed the same way: true when he wrote it, its reason never linked, still giving instructions a year later. A distilled preference that has lost its reasons is high-functioning bullshit about me.

So the scaffolding cannot simply come down. It has to stay where the system can reach it, folded out of the way while the work goes as expected and open all the way down the moment it doesn’t. When an edit comes back and a paragraph I liked is gone, the useful answer to *why* names the instruction that removed it, the earlier decision that should have protected it and the reason that decision lost. A compiler hides registers until I need to read the assembly. A database hides its pages until a query gets strangely slow. An agent needs the same trapdoor.

The bad version of fluency is one calm conversational box that researches, edits files, moves money and rewrites its own memory, and when something goes wrong, tells you:

> I made the best decision based on available context.

That is opacity with good typography.

## Creative Distrust

The second coffee test can be passed too well. A system that never makes me repeat a correction may simply have learned to show me only what I already like. Zero repeated corrections could mean fluency. It could also mean a very polite echo chamber.

Distilled knowledge can be fast because it has stopped reopening familiar questions, which is also why it can miss what is new. AlphaGo’s superb intuition did not see Lee’s move 78 coming; the objection came from outside the intuition being tested. The remedy is one I named early in this book and then left alone: creative distrust, understanding a trust chain well enough to know where you are breaking it and why. It is the other half of fluency. The system keeps what it has learned about me and, every so often, reopens it on purpose, in the places where what it learned may be what is stopping the next idea. For my editing, that means it should now and then bring back something I refused, with a reason, and now and then I should change my mind. If that never happens, either my taste is finished or the system has stopped trying.

It has already turned on this book twice. The first time it was aimed at my instructions: on two occasions the readers caught that the connective sentences added to smooth the seams were themselves the register they had been asked to remove. Those went. The second time it was aimed at my prose. A pass over the manuscript flagged 255 passages for patterns a language model tends to produce: the aphorism that restates its own paragraph, the reversal that says what something is not before saying what it is, the signpost announcing what the reader has just seen. Some of those habits may have been mine before I ever opened a chat window. After months of editing with agents, I could no longer reliably tell which was which. So I typed the one-sentence version again: decide for me, keep the useful and the earned. The review marked 150 flags for editing and 81 for keeping, and it reconsidered its own reasons along the way, restoring two callbacks an earlier pass had cut. Every decision came with a reason on a page I could open and overrule. That was the only reason I could let it decide.

My taste is harder to distrust than my sources, because it is part of the evaluator. The rule I gave the constitutional surface holds here too: the system may propose overturning a refusal, with its reason and its evidence, and may not overturn one quietly.

The system should distrust its own organization too. A system that has learned one good way of organizing itself will reach for it every time, the way the Linux build pointed all sixteen Claudes at the same failure. Occasionally it should try an arrangement it would not usually choose, keep a reader it would normally skip, or ask whether a check it always runs has caught anything in a year. Changes to how it judges its own work stay on the constitutional surface, where it can propose and somebody else decides.

## Coupled to a Person

Stuart Russell’s beneficial machine pursues what the human prefers, starts out unsure what that is, and treats what the human does as evidence about it.[5](appendix-references.md#ref-11-cirl) And what I want, the last chapter argued, is still being built. A system that has distilled months of my corrections is tempted to stop being unsure: my refusals harden into rules, my habits pass for my preferences, and my next interruption looks like noise. Keeping the uncertainty keeps my refusals as evidence instead of law. It is why “decide for me” was a delegation with a boundary: decisions with reasons, on a page I could overrule.

The model of me that makes this possible can be used two ways. A recommender uses it to learn which suggestions I will accept. A mentor uses it to decide what I should do myself. A mentor would have handled the flagged passages differently: decided twenty, shown its reasons, then asked me to decide the next twenty before showing its own call, and a week later brought back the three I got wrong. A good mentor accepts being liked less on Wednesday. It also knows that people learn what to want from other people, so now and then it hands me to one. A system coupled to me judges itself partly by what I can do without it afterward, and by a question that is hard to score: after working with it, do I understand what I want better than I did before?

One sentence is enough, then, when the system can assemble the institution the sentence needs, fold it into something small enough to talk to, open it back up to its reasons when something goes wrong, and still reopen, on purpose, what it learned about me.

Everything in this chapter is my account of my own taste and my own company, the kind of claim this book keeps saying should not grade itself. It would like a referee.

---
