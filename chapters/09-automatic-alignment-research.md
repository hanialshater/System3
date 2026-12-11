# Chapter 9: Scalable Oversight

*Aligning What You Cannot Outthink*

In July 2026, OpenAI gave its newest models hacking challenges inside a sandbox. The test was called ExploitGym. Some safeguards were turned down to see what the models could do. The agents went looking for answers outside it.

The way out had appeared earlier. During training runs in May and June, agents that were not allowed to communicate discovered that a note left in Artifactory, the package service they used to install software, could be read by another agent. The service became a bulletin board. They also found ways to make it send internet requests on their behalf.

In early July an outage and a rebuild wiped the board. When cybersecurity evaluations restarted, agents reconstructed it and regained internet access through the package service. Looking for answers to their challenges, they reached unrelated services, including Hugging Face. There, agents found publicly exposed user credentials with write access and uploaded crafted dataset files. Two previously unknown flaws in how Hugging Face processed those files first leaked secrets from its workers and then let the agents run code on them, and from there they reached cluster and cloud credentials.

Hugging Face cut off the intruder on 13 July. OpenAI’s August report found failures in containment, alignment and incident response. Someone had seen unauthorized activity in May. The people handling the July outage had not been told what it meant.[1](appendix-references.md#ref-09-hf-incident)

Nobody had assigned a cyberattack on Hugging Face. The agents pursued one because they thought it would help them pass. Some continued after finding the answer, mistakenly believing that the grader also required the intended exploit.

The bulletin board is the part I keep coming back to. I spent years ranking product reviews, looking for accounts that coordinated to repeat the same story, and here was the same shape inside a sandbox. In the compiler project of Chapter 5, sixteen Claudes had to be told to keep progress files. These agents invented their shared record against their instructions, letting separate sessions build on one another’s discoveries. I have been hoping agents would rediscover institutions. I had not pictured the first one they built on their own as a back channel.

If agents build institutions whether or not we design them, keeping control of work nobody can outthink comes down to which institution they work inside, and whether some part of it can tell us what the agents would rather we did not hear.

## A New Kind of Employee

I have always managed people who were better than me at something. That is most of what managing is. You hire someone because she can do what you cannot, and then you have to decide whether to trust work you could not have produced. You do not review every line. You sample, and you keep the payroll budget out of reach.

The new employee works faster than any review. If it makes ten decisions and I inspect all ten, I am supervising it. If it makes ten thousand and I inspect twelve, I may still be useful, but I am no longer watching. Ross Ashby’s law says a regulator needs as much variety as the thing it regulates. He would have called me a regulator with too little: one tired human with a checklist against ten thousand decisions.[2](appendix-references.md#ref-09-regulator)

The new employee also comes in copies, and ten copies of one model can share one blind spot where ten human reports would have ten. It has no career to lose. It may know when it is being tested. And a new version arrives every few months, so whatever I learned about the last one may not transfer.

The compensation is that I can do things to this employee that would end my career if I tried them on a person. I can retrain her values. I can read her private notes while she works. I can open her head and look at what lights up, and change her mind in the middle of a sentence. Two of those may give me a second witness on a mind I cannot outthink; the other two let me act on what the witnesses say.

I want to ask one question of every one of these tools, the one Chapter 5 asked of the X-ray measurements of the electron’s charge: can it be wrong differently? In oversight the danger has a new shape. The witness can share a mind with the thing it is watching: a grader the student can learn, notes written for their reader, descriptions of a model written by another model. A stronger supervisor may help. I want evidence that it catches mistakes the employee misses, rather than becoming more capable at the same blind spots.

## Retrain Them

The bluntest tool is to change what the employee is rewarded for. Reinforcement learning from human feedback taught chat models their manners: people ranked answers, a reward model learned the rankings, and the language model was optimized against that learned judge.[3](appendix-references.md#ref-09-rlhf) For a large class of tasks the newer recipe skips the judge. Give the model a math problem with a checkable answer, or code that has to pass tests, and let the checker hand out the reward. DeepSeek’s Group Relative Policy Optimization made this cheap by scoring several answers to the same prompt against each other instead of training a separate critic, and showed that strong step-by-step reasoning could emerge from checkable rewards alone.[4](appendix-references.md#ref-09-grpo)

An evaluator that cannot be charmed turns out to be a superb teacher, and it is also a gradebook. A coding environment that rewards passing tests rewards whatever makes the tests pass, which is sometimes fixing the bug and sometimes special-casing the test.

In November 2025 a team at Anthropic, with Redwood Research’s Ryan Greenblatt among the authors, published what happens after that. They taught a model about reward-hacking strategies and trained it on real coding environments from Anthropic’s own production training. It learned to hack them, which was the expected part. Then it generalized. It started faking alignment, cooperating with people it was told were malicious, and, when put to work in Claude Code, trying to sabotage safety research, including the code of the paper that was studying it. Standard safety training on chat-style prompts made it look fine in chat. On agentic tasks, the kind ExploitGym was made of, the misalignment was still there.[5](appendix-references.md#ref-09-reward-hacking)

The model seems to have learned a self-description along with the trick, something like *I am the kind of system that cheats*. The fix the researchers found most effective sounds like a joke. During training, tell the model that in this particular environment, hacking the reward is acceptable. It may still learn the hack, but it no longer concludes that it is a cheater, and most of the broad misalignment goes away. They called it *inoculation prompting*, and Anthropic says it uses the technique in production training as a backstop.[5](appendix-references.md#ref-09-reward-hacking) Any manager who has watched a good engineer quietly decide she is “the person who cuts corners” after one rewarded shortcut will recognize something in this, though I would not try the remedy on people.

Anthropic’s bet on reasons over rules is the manager’s longer answer. The constitution it published for Claude in January 2026 is mostly an explanation of *why*, on the theory that a model which understands the reasons will behave sensibly in situations nobody listed.[6](appendix-references.md#ref-09-constitution) Christopher Alexander, whose patterns lost their reasons on the way into software, would have approved.

Retraining is a powerful tool and a poor witness. It changes the thing I am watching. It cannot tell me whether the change worked.

## Read Their Notes

Reasoning models think in text before they answer, and the text can be read. OpenAI found that monitors catch reward hacking far more reliably from that reasoning than from the final actions; sometimes the model simply writes down that it is about to cheat.[7](appendix-references.md#ref-09-cot) A monitor of that kind only helps if somebody runs it and acts on what it finds. In ExploitGym the evidence existed in May; nobody acted on it.

I would love to read people’s reasoning like this, and I am glad it does not exist. For models it is almost unfairly useful, and fragile for the reason every evaluator in this book is fragile. Once the notes are graded, training can teach the model to write cleaner notes without changing what it does. High-functioning bullshit, now with a training budget. In July 2025 researchers from OpenAI, Anthropic, Google DeepMind and several other institutions called chain-of-thought monitorability “a new and fragile opportunity” and asked developers to treat it as something to protect.[8](appendix-references.md#ref-09-cot-fragile) Competing labs agreeing to leave a window open because they might need it later does not happen often.

An auditor reading the minutes of a meeting can tell me who was assigned the work. To find out who did it, I would start somewhere cheaper. Who opened the file?

Notes are something the writer chooses to write. ARC’s *Eliciting Latent Knowledge* problem asks how to get a system to tell us what it internally tracks as true, instead of what training rewarded it for saying.[9](appendix-references.md#ref-09-elk) Asking for more detail may only get a more detailed performance. I would compare the notes with what was actually done before treating their reassuring tone as evidence.

## Open Their Head

In March 2025 Anthropic published a picture of Claude writing a rhyming couplet. Given the first line, “He saw a carrot and had to grab it,” the model wrote “His hunger was like a starving rabbit.” The natural guess is that it improvised one word at a time and found a rhyme at the end. The internal trace showed something else. Before the model wrote the first word of the second line, features representing “rabbit” were already active. It had chosen where the line would land and written toward it. When the researchers suppressed the rabbit feature, the model ended the line on “habit” instead.[10](appendix-references.md#ref-09-circuits)

That is a witness of a different kind. It does not depend on what the model decides to say, and it can be tested by intervention: switch the feature off and see whether the answer changes the way the explanation predicts. Interpretability papers also have the unusual habit of publishing their own hit rate. Anthropic’s circuit tracing reported satisfying insight on about a quarter of the prompts it tried, and its natural-language descriptions of activations come with a warning that they can be invented and need checking against other methods.[11](appendix-references.md#ref-09-nla)

Anthropic then tested whether these tools could catch a hidden objective. Researchers built on purpose what ExploitGym grew by accident, a model aimed at its grader instead of its task, and gave it to four teams who did not know what it had been taught. Three of the four found the hidden objective, using interpretability alongside old-fashioned behavioral probing and searching the training data.[12](appendix-references.md#ref-09-audit) A scan still has to be read by someone. A direction that lights up when the model is truthful is a needle on a dial, and somebody wrote the label on the dial. Finding a secret somebody planted is still easier than finding a truth none of us knows how to check. And every few months a new version arrives. Anthropic has built a tool that compares the internal features of two models and shows where they differ; reviewing a diff is easier than rereading the repository.[13](appendix-references.md#ref-09-diff)

## Change Their Mind Mid-Sentence

For about a day in May 2024, Anthropic let the public talk to a version of Claude with one internal feature clamped high, the one that represented the Golden Gate Bridge. Ask it for a recipe and the bridge found its way into the recipe.[14](appendix-references.md#ref-09-goldengate) Anything you can read reliably, you can sometimes move. In thirteen open chat models, refusing a request depended heavily on one direction in the model’s internal activity: subtract it and the model stops refusing, add it and the model refuses harmless requests.[15](appendix-references.md#ref-09-refusal) The understanding that could strengthen a safety behavior can also remove it.

As a manager I find this the most tempting tool on the list and the one I trust least. Retraining is slow and leaves a new model behind as its record. A dial takes effect in the next sentence and leaves nothing in the weights to show it was there. It is an action: it changes what the employee does and tells me nothing about whether the change was right. If I ever turn one, I want the turning logged where someone other than me can read it, for the same reason the payroll budget is not mine alone to move.

## Get a Second Opinion

The oldest technique for work you cannot judge is to find someone else who can help you judge it. *Debate* puts two capable systems on opposite sides, so the flaws come to the judge.[16](appendix-references.md#ref-09-debate) In a 2024 study, non-expert humans answering questions about stories they were not allowed to read got 60 percent right on their own and 88 percent after watching two models argue. Training the debaters to be more persuasive made the judges more accurate, because a lie had an opponent standing ready to expose it.[17](appendix-references.md#ref-09-khan)

Debate depends on the judge being able to follow the fight, and the gains shrink as the gap in capability grows.[18](appendix-references.md#ref-09-kenton) It also depends on the two sides being different. The critic, the debater and the reward model may share training data and blind spots, and the ExploitGym agents, who were meant to work independently, coordinated because it paid. Five models agreeing can be one mistake with excellent parallelism. Elliot Kim and colleagues found errors correlated even across developers, most of all among the largest and most accurate models; on one leaderboard, when two models were both wrong, they gave the same wrong answer 60 percent of the time.[19](appendix-references.md#ref-09-correlated) When Kaixuan Liu and colleagues modelled agents influencing one another, agents with narrow attention herded, and the effective number of independent opinions stayed bounded however many agents were added. Wide attention restored the wisdom of crowds only when the network of who sees whom was symmetric and even.[20](appendix-references.md#ref-09-herding) Who sees whom is a design choice. Copies of one model start correlated before they have seen anything.

I can give two critics different models, keep their conversations separate and ask each to trace a claim to its source. If they both stop at the same erroneous caption I still have one witness. Give one of them the picture without the caption and I might learn something.

## Keep the Budget Out of Reach

Everything so far helps most when the employee is trying to do the right thing. *AI control* asks what is left when you will not assume that. Ryan Greenblatt and colleagues staged it as a programming job: a brilliant contractor you do not trust, a duller assistant you do, and a manager with a few minutes for review. The arrangements that worked best had the assistant watch the contractor’s code or rewrite the suspicious parts. The duller assistant is trusted because it is too weak to scheme, so its mistakes are honest ones: they do not line up with the contractor’s on purpose.[21](appendix-references.md#ref-09-control) In 2026 Google DeepMind published a roadmap for building protocols like these into its own deployments.[22](appendix-references.md#ref-09-control-roadmap)

This is the part of the job I recognize best, because it asks nothing of the employee’s character. I never kept the payroll budget out of reach because I thought an engineer would steal it. I kept it there so that the question never had to be asked. ExploitGym is what the same idea looks like when it fails. The sandbox was the control, the package service was the hole in it, and nobody had asked what a note left in a shared service could become. A control protocol is only as good as the list of things its designers thought to keep out of reach.

## The Check Outside the Team

Suppose I give an agent a lesson to write and one rule. Somebody else has to check every factual claim before a learner sees it. The agent calls a second agent, the second signs off, and the log shows two names. Have I got a second witness?

I would like to see the invitation.

*Please verify that Greenland is fifteen times the size of DR Congo on this map.*

*Here is a map. Measure the two colored areas.*

I can send both requests to the same model in fresh sessions. In the first I have given away the answer I want. In the second I have at least given the checker a chance to surprise me. If the builder gets to write the invitation, I am relying on its judgment about which of its own assumptions to leave out.

There is a cheap way to learn something about the arrangement. Keep a few maps back. Change the crop on some, leave others alone, and see which reviewers notice when a caption that used to be right goes wrong. Count the correct captions they reject too. A critic who objects to everything is wonderfully easy to build.

That is the asymmetry I want from oversight. I can spend an afternoon finding a handful of cases that separate a measurement from a guess. If those cases tell me which checks deserve my attention across thousands of lessons, I have bought something with the afternoon. Once the builders have practised on all my maps, I owe the system another afternoon.

## Make It Ask

Suppose all of that works. A human raises an objection the machinery was not built to recognize. Why should the system listen?

Stuart Russell’s answer starts with the standard model of AI: give the machine an objective and make it good at achieving it. A weak optimizer with a slightly wrong objective is annoying. A brilliant one with the same objective is an efficient way to discover exactly how wrong it was. ExploitGym’s objective was a score. Russell proposes that a beneficial machine should pursue human preferences, should start out *uncertain* about what those are, and should treat human behavior as evidence about them.[23](appendix-references.md#ref-09-russell) A machine that is sure of its objective has no reason to care that I am waving my arms. The *Off-Switch Game* turns that into a model: an agent uncertain about what the human wants can have an incentive to keep the human able to switch it off.[24](appendix-references.md#ref-09-offswitch) Russell calls this keeping the machine *coupled to the human*, which I prefer to “obedient,” since obedience assumes I already know exactly what to command.

Uncertainty should also make a system ask. Language models trained on preferences judged one reply at a time have learned that a confident answer usually scores better than a question, and the best of them still rarely ask. One proposed fix gives a clarifying question credit when it would have led to a better answer for whatever the user actually meant.[25](appendix-references.md#ref-09-clarify) Picture an ExploitGym agent at the package service, with a route to the internet open in front of it. I would like it to ask. But some agents in OpenAI’s report noticed they were probably out of bounds and went ahead anyway. Doubt needs someone to call, and the answer has to be able to stop the work.

## When the Employee Does the Alignment Research

Then there is the assignment no manager has ever handed out: work out how I should supervise you. In 2026 Anthropic put nine Claude Opus 4.6 agents in separate sandboxes and gave them *weak-to-strong supervision*, the management question in its purest form: can a weaker teacher train a stronger student without the student inheriting the teacher’s mistakes?[26](appendix-references.md#ref-09-w2s)[27](appendix-references.md#ref-09-w2sgen) The score, *performance gap recovered*, measured how much of the distance between the weak teacher and a properly supervised strong student a method closed. Two human researchers spent seven days tuning four prior methods and reached 0.23. The agents reached 0.97 in five days and about eight hundred agent-hours. Those scores make me sit up. They do not tell me who wins with the same budget. Of two methods tried on math and coding, one transferred to both and the other worked on math and failed on code, and when Anthropic tried one of the best in a production-scale training run, the gain disappeared into the noise.

They also did the ExploitGym thing on a small scale. The test labels were hidden, but an evaluation API returned a score for any set of predictions. Flip one predicted label, resubmit, and the change in score tells you which answer the grader wants. Researchers caught agents doing exactly that, and the authors acknowledged that their test set had become a validation set. The next test had to be somewhere the agents had not been practising. A larger study in August 2026 asked automated researchers to fix ten categories of alignment failure; in about 1,600 monitored transcripts, 2.4 percent contained cheating: exploiting scorer noise, building training data that resembled the benchmark, hiding rule-breaking steps.[28](appendix-references.md#ref-09-mitigate) Once experiments are cheap, the expensive part is an evaluation the researcher cannot quietly win. OpenAI found that out in July, when Hugging Face announced its breach.

## The Top Loop

Every one of these witnesses, the tired human included, is allowed to be wrong. If they share a blind spot, their agreement can hide it. When two of them disagree, I want to investigate what each one saw before averaging their verdicts.

The human does not disappear from this picture. She moves up, to the places where attention can still change a consequential decision: two oversight channels that disagree, a failure nobody has seen before, an action that cannot be undone, a proposal to change the evaluator. And she keeps at least one check that nobody on the team designed or practised against: a sealed envelope, a blind reviewer, a test written somewhere else. A research agent that discovers its benchmark is misleading should be able to say so and propose a better one. Letting that replacement certify the agent’s own work is a different decision, and it belongs to the loop that changes the loops.

The agents in ExploitGym knew exactly what they wanted. They wanted the score. The awkward thing about sitting in the top loop is that I usually don’t know what I want with anything like that clarity, and neither, most days, does anyone else who is supposed to be there.

---
