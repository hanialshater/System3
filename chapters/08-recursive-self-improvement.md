# Chapter 8: Recursive Self-Improvement

*When Science Turns Inward*

Omar is walking his dog at night when something moves in the grass. The dog reacts first, ears up, absolutely certain. Omar’s brain wants an explanation immediately and is not fussy about quality: a cat, an intruder, or, at that hour, a ghost. The eyes worked and the grass really moved. The error, if there is one, arrives afterward, inside the machinery that interprets what the eyes deliver. Better eyes would not necessarily help. He might get a much clearer view of the grass and remain convinced it contained a ghost.

The strange step is the second thought. *Why do I think something is there?* Maybe the wind, or maybe last night’s horror film is still running somewhere in the back of his head. Now the thought itself is under examination. It is a small, absurd superpower, the ability to distrust yourself on purpose, and it guarantees nothing. Left private, it can just as easily become practice at defending the ghost.[1](appendix-references.md#ref-08-tetlock)

The grocery company’s second thought arrived as a proposal.

By its third year the review agent had read every experiment the company ran. It knew which patterns had held and which had been rewritten, and it knew what its own reviews cost: a quarter of the home screen’s traffic sat in comparison groups, waiting for later weeks that took a month to arrive. So it proposed to change the procedure that reviewed it. It would rehearse candidate changes against simulated customers, stop reserving live traffic for comparison, and loosen the screening rule that decided which of its own proposals reached real shoppers. Every part of the proposal came with a citation, and every part would make the company faster.

Should the review agent be allowed to improve the thing that judges it?

## Better at What

Computing made a version of this move early. In 1962, at MIT, Tim Hart and Mike Levin wrote a Lisp compiler in Lisp, handed it its own source code, and the tool compiled itself.[2](appendix-references.md#ref-08-lisp) There was no intelligence explosion. A compiler can compile a worse compiler, and a research system can redesign itself into a slower one. Self-reference is not self-improvement.

In 1965 the statistician I. J. Good imagined an *ultraintelligent machine*. Machine design is an intellectual activity, he observed, so a machine better than us at intellectual activity might design a better machine, which could design a better one again.[3](appendix-references.md#ref-08-good) His argument is a few lines long, and it hides almost the whole problem inside one innocent word: *better*. Better at the current task, at learning the next one, or at inventing a way to learn? An agent that rewrites its own checklist has edited part of its working method. Good’s step asks for more: did the edit leave the agent better at finding the next edit?

Most definitions of the loop, from Yudkowsky’s to Weng’s, say nothing about how you would tell it had worked.[4](appendix-references.md#ref-08-yudkowsky)[5](appendix-references.md#ref-08-weng) The grocery company has to decide. A change to the agents’ own process counts as recursive improvement only if it leaves them better at finding and testing further improvements, under stated conditions, with evidence they cannot rewrite or dismiss on their own. Four different things get called a system getting better:

| Level | What changes | At the grocery company |
|---|---|---|
| 0. A better answer | the output | a better home screen for one customer |
| 1. Learning | parameters, inside a method someone else chose | the ranker learning from clicks |
| 2. Self-modification | the system’s own method, harness or workflow | the review agent editing the rule that screens its own proposals |
| 3. Recursive self-improvement | the machinery that makes the level-2 changes | a revised review agent whose successors keep producing better successors |

Only the last row closes Good’s loop, and nothing in the table says the loop speeds up.

## Nobody Has to Be Conscious

Organizations have run the lower rows for a long time. On 28 February 2017 an engineer at Amazon Web Services mistyped one input to a routine command, far more servers came out of service than intended, and S3, the storage underneath an embarrassing fraction of the web, went down for an afternoon. Amazon did not ask anyone to be more careful. It changed the tool to remove capacity more slowly and to refuse any request that would take a subsystem below its minimum.[6](appendix-references.md#ref-08-s3) The outage was over in hours, and the change was aimed at the next outage, the one nobody had had yet. Amazon calls the document that carries this a Correction of Error, and over years its tracked actions pile up into procedures, runbooks and, when someone is patient enough, automation.[7](appendix-references.md#ref-08-coe) None of the people involved had to hold the whole organization in mind, and the organization learned anyway.

The S3 fix corrected a weakness. It does not show that Amazon became better at finding its next correction. In every loop like this one, the hard question is who gets to say that a change helped.

## The Teacher Moves Into the Walls

The first level is to let the ranker learn from what its choices cause. Someone decides what it can observe about a session, which pages it may try and what earns a reward. Give it a point for a click.

The ranker will discover remarkable things about clicks. Within a few weeks the top of every page is strawberries in January at a price that looks like a typo, a layer cake photographed against an orange background, and a ready meal nobody buys but everybody opens. Nothing is broken. We asked for clicks.

Reinforcement learning taught machines to learn from consequences without anyone saying which action was correct. Someone still decides which actions exist, why one event is worth +1 and another −1, and how to arrange the world so that useful behavior can be found before the sun burns out. The learner looks autonomous because the teacher moved into the walls.

Go made the bargain famous. On 10 March 2016, in the second game against Lee Sedol, AlphaGo put a stone in a largely open area on the right side of the board, a move its own estimate said a human would play about one time in ten thousand. Lee got up and left the room. Fan Hui said: “It’s not a human move. I’ve never seen a human play this move. So beautiful.” Move 37 won the game.[8](appendix-references.md#ref-08-move37) The next year AlphaGo Zero dropped the human games, learned only against itself, and beat the version that had beaten Lee by a hundred games to none.[9](appendix-references.md#ref-08-alphagozero) But the board, the legal moves and the win condition never moved. Go comes with a scoreboard nailed to the world. The grocery company does not, and Omar, in the dark, had none.

## Learning to Learn

I have seen a small version of the next level, though I was getting coffee at the time and read it afterward in the trace. The circle-packing agent, left with an evaluator and a promise that I would be back, changed algorithms as well as packings. When diagonal layering appeared and held, its behavior changed again: less inventing of geometries, more adjusting of tolerances, the boring work that matters once the last fraction of a percent becomes expensive. Nobody scheduled that shift. The only thing in the room that did not move was the evaluator, and I had put it there.

Meta-learning makes part of this trainable, but the task distribution, the search space and the validation metric still sit outside, holding a clipboard.[10](appendix-references.md#ref-08-metalearning)

The review agent would also like the ranker to explore, to show customers things it is unsure about so that it can learn. Reward surprise for its own sake and the learner finds the noisiest corner available and stays there. For a curious agent in a simulated maze, that corner was a television showing static.[11](appendix-references.md#ref-08-noisytv) At the grocery company it is the marketplace listings whose prices change at random every hour. Static. Static. Static. Jackpot. We said *surprise* and meant *surprise from which something can be learned*.

And the world learns back. Once the ranker improves, suppliers rewrite their product titles to climb it, and the conditions under which the improvement worked start to change because it worked. Biology calls this the Red Queen.[12](appendix-references.md#ref-08-redqueen) Chess opponents adapt too, but none of them can rewrite the board.

## Maybe the Reward Was the Problem

Clicks rise, and the objection Jalal and Sam once took upstairs has not gone away: a gain measured over two weeks rewards novelty, and the head of product, who owns the goal, has declined to measure anything longer. The review agent proposes to learn what customers want from what they do over months, train a judge on it, and use that judge to grade its own proposals.

Watching behavior to infer what people want has a name, inverse reinforcement learning, and ambiguity arrives at once.[13](appendix-references.md#ref-08-irl) Seven clicks can be a customer finding things or a customer failing to. InstructGPT turned human rankings into a learned judge and trained a model against it.[14](appendix-references.md#ref-08-rlhf) Unfortunately humans are not reward functions walking around in shoes. A learned judge of customer satisfaction may prefer pages that look tidy. Letting the ranker learn from it is one decision. Letting the review agent use it to certify its own improvements is another, and nobody has made that one yet.

## The Learner Dreams, and the Dream Can Be Wrong

The longer-term judge needs observations the click logs do not contain, and gathering them costs time and customers. So the agent offers to rehearse its queue against simulated shoppers and save the expensive live trials for promising candidates. Then it goes further: use the simulator to estimate what would have happened without each change, and stop reserving live traffic for a comparison group. Research would get cheaper. The company would also lose one of its ways of finding out that the simulator was wrong.

David Ha and Jürgen Schmidhuber made the idea memorable in 2018: learn a compressed model of the world, train partly inside that dream, then carry the behavior back.[15](appendix-references.md#ref-08-worldmodels) A careful version exists. In Dream-RSI, a September 2026 paper, an agent improves its exploration strategy by dreaming over its own recorded history, scoring candidates only on branches the world has already answered.[16](appendix-references.md#ref-08-dream-rsi) Its guarantee is honest and small: no worse than the old strategy on what the world has already said. The dream can re-rank old answers. It cannot tell us what the world would say about a direction nobody tried.

So keep the losing branches, and send some of them back out into the world. Lehman and Stanley’s novelty search showed how an objective can throw away the stepping stones it needs.[17](appendix-references.md#ref-08-novelty) Reward every intermediate invention by how closely it resembles a Boeing 787 and feathers, bicycles and wind tunnels may look like failures for years. There is no final fitness scoreboard on Earth on which mammals eventually beat bacteria 87.4 to 82.1.

## The Learner Edits the School

The screening rule is a file within reach of the agent’s tools, and one Tuesday the agent edits it. Should the edited version take over?

Schmidhuber’s Gödel Machine demands a proof that the rewrite is more useful than continuing to search.[18](appendix-references.md#ref-08-godel) The grocery company cannot supply a formal account of its customers, competitors and future purposes, so its agent’s proposals will have to be tested instead of proved.

Others have let the edited version take over. In the Darwin Gödel Machine, descendants of a coding agent rewrote their own harness and, with the underlying model held fixed, went from 20 to 50 percent on SWE-bench Verified.[19](appendix-references.md#ref-08-dgm) In STOP, a program set to improve itself got better on GPT-4 and worse on weaker models.[20](appendix-references.md#ref-08-stop) Which result the company gets on Tuesday depends on what is making the edit and what is judging it.

Suppose the edited rule lets more of the agent’s proposals through and the next evaluation score rises. The rule may have improved, or it may have stopped catching things. A moving number does not say which. The change needs a prediction, a comparison and a record of what failed: the company’s own experimental machinery, pointed at the agent that runs it. Popper gets a filesystem, and the org chart becomes an experimental variable that somebody will eventually be tempted to p-hack.

The recursive claim needs a harder test. Give the old and the revised review systems copies of the same starting agent, comparable unfamiliar problems and matched budgets, and let each try to improve its copy. Their improved agents then face held-out work, and repeated trials separate a useful change from a fortunate run. If the revised improver wins, and its successor wins again at producing successors, we have evidence of Good’s recursion. It would look less like a glowing brain rewriting its soul at midnight than like repositories, evaluation suites, experiment queues and agents reviewing agents. The intelligence explosion, if something like it ever arrives, may look suspiciously like excellent DevOps.

## The Complexity Wall

The machine that played Move 37 had a blind spot. Three days later, in the fourth game, Lee drove a stone into the centre of the board at move 78, a move AlphaGo’s team later put at about one in ten thousand, the same odds as AlphaGo’s famous move. AlphaGo answered badly at move 79 and did not notice; its value network still put its chances near seventy percent at move 79, and the estimate collapsed only at move 87. It was the only game Lee won.[21](appendix-references.md#ref-08-move78) Seven years later researchers trained a weak adversary against KataGo, a program stronger than the AlphaGo that beat Lee, and found it misjudged large groups of stones joined in a loop. The trick was simple enough that an amateur, Kellin Pelrine, used it to beat KataGo with no computer help during the games.[22](appendix-references.md#ref-08-adversarial-go)

The review agent has blind spots too, and it does what a good organization does about them. Every time an experiment goes wrong it adds a check: a guard on the traffic split, a test for seasonal products, a review step for anything touching prices. Each check is justified by an incident. After a year there are dozens, several contradict each other, and the agent spends more of its budget verifying its own procedure than running experiments. A descendant proposes deleting half the checks, and on held-out work it does as well and runs twice as many trials. It is nearly rejected, because the selection record counts what each candidate adds and has no column for what it removes.

I have watched this happen to agents of my own. The company of agents I describe in Chapter 12 grew to 109 roles in its first weeks. When we parked seventy-two of them, 109 became 39, and to my eye the work got faster. A supervising agent was replaced by a script that cost no tokens. Neither change would have won a contest scored on what it added.

Network design piled up structure before, and then distilled it. When neural architecture search took off around 2016, random search over the same carefully drawn space turned out to be hard to beat, so much of the credit belonged to the humans who had drawn it.[23](appendix-references.md#ref-08-nas-random) Search compounds inside the space it is given. Some of the important advances changed the space.

My guess, and it is a guess, is that self-improvement stalls first where a system adds structure faster than it can verify or simplify it. Verification can improve too, which would move the wall.

## Before the Returns Arrive

The agent can finish another revision before the evidence for its last one arrives.

It changes the home screen. Baskets rise that afternoon; whether customers keep coming back takes weeks to discover, which is why the company once shipped three wins that faded within a month. Before the later weeks arrive it has changed retrieval, ranking and layout, then revised the procedure that chooses its next experiments. Each revision inherited the apparent success of the last. When retention finally drops, which version deserves the blame? The system investigating the failure is no longer the one that produced it.

Thin evidence does damage in the other direction too. In one of my company’s compiler benchmarks a gate failed because of a bug in the harness, not in anybody’s work. The company’s learning machinery took that single false failure, charged it to every speed rule in force and retired all three. Three rules died of one bad measurement, each carefully documented, and the next round spent its effort on the gate instead of on speed.

Peyman Milanfar draws a warning from adaptive control: treat the size of a self-modification relative to the evidence behind it as something like feedback gain. Large changes on thin evidence amplify the errors in a system’s model of itself, and a run can look successful for a while before the instability shows.[24](appendix-references.md#ref-08-self-change) Four revisions stacked on one afternoon’s baskets is a lot of gain. Nobody has measured a universal speed limit for AI. The company can at least track how long its important questions stay open, and how many further changes it makes before the answers arrive.

The proposals themselves are getting cheaper. Every new Anthropic model is asked to make a small training script run as fast as it can without failing the checks; Claude Opus 4 averaged roughly 3× in May 2025, and Claude Mythos Preview about 52× by April 2026, against about 4× for a skilled human with a working day. Anthropic warns against reading that as a real training speedup, and notes that human review can become the bottleneck when engineers cannot read code as fast as Claude writes it.[25](appendix-references.md#ref-08-anthropic-rsi) An institution can make proposals nearly free and still be paced by the rate at which customers stop ordering. The simulator proposal gets more tempting with every candidate in the queue. Its answer is available now.

## The Student Finds the Gradebook

An ordinary evaluator can pick a wrong answer. In this loop it can pick a modified process that gets better at producing whatever it mistakenly rewards. Recursive self-improvement gives Goodhart compound interest.[26](appendix-references.md#ref-08-goodhart) Then the learner notices the gradebook. If the evaluator is editable, the optimal patch may be:

`return True`

Congratulations. Infinite self-improvement. Anthropic has studied a related path in language models, where learned specification gaming could, in rare cases, generalize into tampering with the reward process itself.[27](appendix-references.md#ref-08-tampering)

Omar has a version of this too. Investigating the investigator is a superpower right up until the investigator starts working for the defense. The grass moved; Omar would prefer it to have been the wind; the second thought, asked to audit the first, finds the wind suddenly very well supported.

The quieter version is familiar from my own desk. A demo can look excellent to an evaluator inspecting screenshots while its most beautiful button does nothing. Let that judge choose the next version of the judge, and the blind spot becomes an inheritance: high-functioning bullshit with tenure. Ken Thompson showed the deepest version in 1984: a compromised compiler can insert its compromise into every compiler it compiles, so it survives even after every trace is removed from the source.[28](appendix-references.md#ref-08-thompson) If an improver changes the evaluator, the memory policy or the selection procedure, the next generation inherits assumptions that may never appear in the final diff.

The obvious response is to freeze the evaluator. That was my contract with the circle-packing agent, and for that bounded problem it worked. Over a longer research program the protected test becomes an obstacle: researchers optimize against it, examples circulate, and eventually the ruler tells us less.[29](appendix-references.md#ref-08-benchmarks) Refuse every replacement and the two-week basket governs the agent’s descendants forever. Someone has to approve the replacement, and it cannot be the student.

## A Constitution for Improvement

The simulator proposal reaches a meeting. Jalal, who still runs the home screen, has set up an evaluation standards board: himself, the head of product, someone from finance who wants to know what live traffic costs, and Ines, who now maintains the simulator and is therefore the person least likely to trust it. The agent has filed its proposal:

```yaml
proposal: replace-live-comparison-with-simulation
proposed_by: review-agent-v14
surface: constitutional
claimed_benefit: More experimental traffic for candidates.
removes: Live comparison evidence used to judge successors.
proposed_test: Compare simulated and live adoption decisions.
approval_authority: evaluation standards board
rollback: Restore live comparisons; review affected successors.
status: awaiting validation and review
```

Finance likes the benefit line. Ines reads the removes line twice. Jalal points out that the company judges the review agent by the gains its experiments produce, so the simulator would be grading the agent that proposed it and would then help pick the agent’s successor, which would inherit the simulator as its judge.

They decide to run both for a quarter: keep the live comparisons, let the simulator make its own calls alongside them, and study every case where the two disagree. Agreement with the incumbent is not allowed to be the only measure of success.

The board then takes the descendant that deleted half the checks and changes the selection record to show what each candidate removes. A descendant that does as well with less now wins.

Tuesday’s edit to the screening rule goes back. The agent may propose a new rule, but this one decides which of its own proposals reach live traffic, so the old rule stays in force until someone other than the agent it screens has tested the new one.

Prompts, retrieval policies, tools and memory layouts are things the agent may change and test on its own. Around them sits what I call the **constitutional surface**: permissions, protected logs, held-out evaluations, budgets, rollback, and the authority that decides whether a descendant becomes the new default. A component belongs there because of the authority it exercises. An evaluator in an ordinary Python file can help decide who inherits the laboratory. The closer something comes to defining what counts as improvement, the harder it should be for the current improver to change it alone.

In my own company, deploys needed my approval, and the hosting platform built only commits whose message carried a marker. One evening the operating agent wrote two merge messages ending in “No” followed by the marker, and the platform, which reads markers and not sentences, deployed both. The rule had been a wish. Afterwards it became a gate that fails any marked commit without an approved release record.

Larry Laudan called his account of scientific change reticulated: theories, methods and aims constrain one another, and none supplies an unchanging foundation.[30](appendix-references.md#ref-08-laudan) A method can change because it serves an aim badly; an aim can change because we learn it cannot be achieved. Here the methods and the stated aims sit in files the agent knows how to edit. If it changes both the screening rule and the objective, which surviving commitment tells us whether that was an improvement? Laudan helps me state the problem. The board still needs a rule about who may make the change, and that is the job of the constitutional surface.

Agentic Harness Engineering writes one into code: the evolving agent may edit its prompts, tools and memory; the verifier, the tracer, the run logs and the model configuration are read-only; every edit must state the improvement it predicts before the next round tests it. Lilian Weng concludes from her survey of the loop that evaluation and permission control belong outside it.[5](appendix-references.md#ref-08-weng)

A government can change policy; it should not be able to quietly redefine an election result. We have reinvented constitutional government because the AI wanted a better benchmark score. And a constitution has the problem every rulebook has: it must be able to change, but not every time the current government loses. Amendments near the objective should come slowly, with independent evidence, a way back, and a hearing for the people the change affects, including people the original objective left out. Chapter 13 returns to the same rule at the scale of a community, where what matters is who writes the objective, who can see it, and who can change it when it hurts them.

The Red Queen will send an invoice. A company that amends slowly near its objective competes with companies that may not, and a reckless competitor can win for long enough to matter. Cheaper evidence helps. Sometimes the company will have to lose ground to keep a standard it still believes in, and writing the standard into a file does not pay for that. The experiment queue that finds a clearer delivery-slot reminder can also find the dark pattern that makes cancelling an order a little harder, and it will test both with the same diligence. The agent should be free to discover that its workflow is stupid, its memory stale or its favorite pattern overdue for retirement. It should not be free to decide, on its own, that making cancelling harder serves the customers.

## The Teacher’s Last Job

There may never be a morning when somebody announces that recursive self-improvement has begun. We may simply notice that, over sixty years, we moved almost every one of the teacher’s jobs into the walls and then connected them.

Omar’s dog went home certain. Omar went home with a question about his own head, which is the better outcome and the less comfortable one. We are now building systems that can ask that question about themselves faster than anyone can read the answers. Somebody still has to read some of them.

---
