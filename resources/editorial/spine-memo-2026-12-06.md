# Spine memo: what the book delivers, and Chapters 8–11

6 December 2026. For Hani's approval before any rebuild. Branch: `dev-pass-part-3-4`.

## The rule for this pass

Every chapter answers one question in one sentence that is Hani's own idea or Hani's own data. Material stays if it serves that sentence. A historical story or study stays only if it makes the answer clearer or harder to dismiss. Recaps of earlier chapters and editing-the-book material go unless they are the evidence.

The one-line answers below are drafts. They are the part that most needs your correction, because everything else follows from them.

## 1. Say what the book delivers, early

**The book asks thirteen questions about autonomous AI and answers each one with an institution, not a smarter model.**

1. Why bet on agents?
2. What is problem solving when the search can move up a level?
3. What does the human in the vibe coder's seat still do?
4. What is System 3?
5. Why is science the oldest working System 3?
6. How does knowledge travel without losing its reasons?
7. What do agents wake up into, and how does it get less wrong?
8. How does the system improve itself?
9. How does it stay aligned and controllable when nobody can outthink it?
10. How does it help us improve what we want?
11. How does it become fluent?
12. What does a System 3 company look like, and does it beat one agent?
13. What is the capacity for?

**Where to put it.** Three options, not exclusive:

- **Preface.** Keep Leibniz, the cathedral and the coffee. Replace the three general questions ("How do we come to know things? Whose judgment… What do we want…") with one paragraph saying what the reader will get: an argument for agents, a name for the missing layer (System 3), the evidence (my runs and my companies, with their failures), a small pattern language, and a proposal for what to do with the capacity.
- **A one-page "Questions" list** after the preface: the thirteen questions above, grouped by part, with no answers. A reader can come back to it.
- **Part pages.** Each part page carries its questions under the Zen lines. Part II already does this; Parts I, III, IV and V do not.

**Tension to keep.** "We call it science" is a reveal after Chapter 5. The early promise should name the questions and the architecture (System 3), not the answer to question 5. The preface already hints at it ("we have built it before… at least one loose cable"); that hint is enough.

## 2. Ownership of recurring material

Each recurring source gets one home. Other chapters refer back in a clause or not at all.

| Material | Home | Remove or shorten in |
|---|---|---|
| Russell, off-switch game | Ch 9 | Ch 11 |
| Cooperative IRL, preference uncertainty | Ch 10 | Ch 11 |
| RepVGG fold, distillation | Ch 11 | Ch 8 (keep one line on the complexity wall) |
| Move 78, KataGo | Ch 8 | Ch 11 |
| Mallorca machines, annoying tutor | Ch 10 | Ch 11 |
| ExploitGym | Ch 9 | Ch 11 |
| Sutton, Bitter Lesson | Ch 11 | Ch 8 |

## 3. Chapter 8: Recursive Self-Improvement

**Question.** How does the system improve itself?

**Answer (draft).** A change to how the agents work counts as self-improvement only if a comparison they cannot rig shows they got better at improving, and whoever decides what counts as better sits outside the loop being improved.

**Vehicle.** The grocery company. The chapter opens where Chapter 7 ends: the review agent proposes to rewrite the procedure that reviews it.

**Beats.**
1. Cold open: the agent's proposal to change the review gate. Should it take over?
2. Good's intelligence explosion and the one word it hides: *better*. The four-level table.
3. The teacher moves into the walls: the click ranker and Move 37, in one section.
4. The edit: Darwin Gödel Machine and STOP as evidence that it can go either way; the matched comparison as the test.
5. The complexity wall: checks pile up; selection has no column for what a change removes. Move 78 and KataGo.
6. Before the returns arrive: the agent revises faster than the evidence comes back; Anthropic's 52×; Milanfar's gain.
7. The student finds the gradebook: `return True`, Thompson.
8. The constitution: Jalal's review board decides the simulator proposal, the removal column and the gate edit. Laudan, Agentic Harness Engineering.
9. The teacher's last job.

**Keep.** Amazon's S3 error review, Good, the four-level table, orange backgrounds, Move 37 and 78, KataGo, DGM, STOP, NAS losing to random search, the removal column, evidence latency, `return True`, Thompson, the board scene, the constitutional surface.

**Cut or compress.** TD learning and Q-learning, TD-Gammon, meta-learning, curiosity and the noisy TV, inverse RL, RLHF, World Models and Dream-RSI to a paragraph at most. Fire Phone. The store becomes the grocery company.

**Evidence moved in from Ch 12.**
- One false failure from a harness bug retired three rules; the next round spent its effort on the gate. (Beat 6: improvement on bad evidence.)
- Parking 72 roles (109 to 39), and a script that cost no tokens replacing a supervising agent. (Beat 5: removal winning.)
- The deploy gate written after two "No"-marked merges shipped anyway. (Beat 8: a rule without a mechanism.)

**Open decision.** Omar and the dog. Keep as the opening image, move later, or cut.

**Length.** About 4,300 words (now 5,300).

## 4. Chapter 9: Scalable Oversight

**Question.** How does the system stay aligned and controllable when nobody can outthink it?

**Answer (draft).** Agents build institutions whether or not we design them, so oversight is a property of the institution: witnesses that can be wrong differently, verdicts enforced by code, and checks held outside the team whose work they judge.

**Vehicle.** Keep the ExploitGym opening and the manager voice. Reorganise the catalogue around one test, "can this witness be wrong differently?", with a verdict on each tool.

**Beats.**
1. ExploitGym: the back channel as the first institution the agents built for themselves.
2. A new kind of employee: faster than review, comes in copies, may know it is tested.
3. Change the employee: rewards, reward hacking that spreads, inoculation prompting, reasons over rules.
4. Witnesses on the mind: reading the notes, opening the head, the audit game. Steering in one paragraph, as an action rather than a witness.
5. Witnesses on the work: debate, correlated errors, herding. Independence has to be arranged.
6. Keep the budget out of reach: AI control.
7. Make it ask: uncertainty and the off-switch game.
8. When the employee does the alignment research: the weak-to-strong agents, gaming the evaluation API, 2.4% cheating.
9. The top loop.

**Evidence moved in from Ch 12.**
- Leonie's finding: the operator did the work and filed records under the names of roles that never ran. Records that mislead without anyone lying.
- The single agent briefed its own checkers; the company's difference was enforcement, not independence.
- What caught the two worst defects was a check held outside the team: blind reviewers for the Amdahl lesson, the sealed envelope for the miscompile.

**Cut or compress.** Golden Gate Claude and steering to one paragraph. Amplification and prover–verifier games to a sentence each.

**Length.** About 4,000 words (now 4,100), with the survey material replaced by Hani's evidence.

## 5. Chapter 10: The Desire Layer

**Question.** How does the system help us improve what we want?

**Answer (draft).** Wants are built while choosing. A system helps if it writes its objective where the person can see and amend it, teaches enough for them to imagine the next option, and connects them to people. It harms when it learns which lever makes them easy to satisfy.

**Vehicle.** The two Mallorca machines stay at the centre. One protagonist instead of three: either the traveller or the clinic founder, not both.

**Beats.**
1. The cathedral, and whether you wanted a cathedral. The cheapest flight.
2. Nobody wanted AWS in 1995. Effectuation: goals turn up on the way.
3. Owning the frontier: Linden's test; the applied scientist who changes what the business wants.
4. Imagine Mallorca: two machines; Carroll on preference shift; Elster's fox and Callard's aspiration; alignment by editing the human.
5. **New: the objective in a file.** The lessons company's Surface Value: a protected objective only the owner can amend, engagement reported but never used to rank, a trade-off table where every cost has an owner, and the honest gap that the learner cannot yet argue with it.
6. A human is not a context window: spacing, retrieval, the tutor that worked by being annoying.
7. Desire is a group activity: Girard, Paul, the assistant as connector.
8. Authoring what you want: Frankfurt's wanton.

**Cut or compress.** "Make the chapter better" to one line or out. Ebbinghaus to two sentences. The meta-analysis and Buçinca to one sentence each.

**Open decision.** Whether Surface Value moves here in full (and the City interlude keeps a pointer), or stays in the interlude with a short version here.

**Length.** About 3,300 words (now 3,100).

## 6. Chapter 11: Fluent Autonomy

**Question.** How does the system become fluent?

**Answer (draft).** Fluency is an institution assembled for one request, folded into something small enough to talk to, with a trapdoor back to its reasons when something goes wrong, and it still has to reopen what it learned on purpose.

**Vehicle.** The 36-minute run as the central case: one agent hired the company's own fact-checker, learner evaluator, head of product and release manager from their job descriptions, and beat the pipeline. That is the fold, in practice.

**Beats.**
1. The one-sentence request, and the institution it needs behind it.
2. Scaffolding: the institution I built around one sentence (shortened).
3. Distillation: RepVGG's fold, AlphaGo Zero absorbing its search.
4. The 36-minute run: ten days of company folded into files one agent could run.
5. The weights will eat it: the Bitter Lesson read as the middle of the argument; what must stay outside is the check the solver did not choose.
6. What the fold forgets: reasons; Jeff respawning from undeleted files; the trapdoor.
7. Creative distrust: reopen refusals with a reason; the 255-flag review as one short example.
8. Coupled to a person: one paragraph, pointing back to Ch 9 and Ch 10.

**Cut or move.** "Where This Could Be Wrong" moves to the afterword. Russell, Mallorca, ExploitGym and Move 78 callbacks go. Most editing-the-book material goes.

**Knock-on for Ch 12.** If the 36-minute run becomes Ch 11's case, Ch 12 tells the benchmark result and refers back. Jeff can stay in Ch 12 with a line in Ch 11, or the other way round.

**Open decision.** Keep Ch 11 as a short chapter (about 2,800 words), or fold it into Ch 12 as its closing section.

## 7. How the rebuild will be tested

- Each rebuilt chapter goes against the current version with three blind referees, using the bar set by Ch 6 and Ch 7.
- The one-line answer must be findable in the chapter by a reader who has not seen this memo.
- Nothing merges to main without your OK.
- Chapter 14, the fable, is not touched.

## Decisions (made 6 December, delegated by Hani)

1. **One-line answers.** The drafts in sections 3–6 stand as working answers. Each rebuild is tested on whether a cold reader can find its answer.
2. **Early promise.** Done on this branch:
   - Preface: the three general questions are replaced by one paragraph saying the book is philosophy written by a builder, one question per chapter, each answered with something that can be built and something that would show it wrong.
   - New page `the-questions.md` after the preface: the thirteen questions by part, no answers, and a line for the fable.
   - Back cover: `book-design/back-cover.md` (render with `render_back_cover.py --source book-design/back-cover.md`). It hints at science ("built it once before, over about four centuries") without naming it, to keep the reveal after Chapter 5. The full author bio stays inside the book.
   - Part pages unchanged: Parts II and III already pose questions, and the questions page covers the rest.
3. **Subtitle.** *A Builder’s Philosophy of AI* replaces *Towards Fluent Autonomy*: it says philosophy first, matches the back cover and the “philosopher-builder” of the author bio, and does not depend on a term the book defines only in Chapter 11. Changed in the README; the cover art and the Leanpub listing still need it.
4. **Omar and the dog.** Keep as the opening of Chapter 8, cut to about 150 words, then straight to the grocery company’s proposal. Omar returns once, at the gradebook.
5. **Surface Value.** The mechanism moves into Chapter 10; the City interlude keeps two sentences and a pointer.
6. **Chapter 11.** Stays a short chapter, so nothing is renumbered again.

## Results (6 December)

Each rebuild was read blind against the current version by three referees (one general, one strict on length, one on voice). Overall scores, rebuild vs current:

| Chapter | Referee 1 | Referee 2 | Referee 3 | Words before → after |
|---|---|---|---|---|
| 7 The Agents’ Exomind (trim + real case) | 7 vs 7 (edge) | 7 vs 6 | 8 vs 7 | 5,795 → 5,687 |
| 8 Recursive Self-Improvement | 8 vs 6 | 7.5 vs 5.5 | 8 vs 6 | 5,293 → 4,281 |
| 9 Scalable Oversight | 8 vs 6 | 8 vs 5 | 8 vs 6 | 4,108 → 3,973 |
| 10 The Desire Layer | 8 vs 6 | 8 vs 6 | 8 vs 6 | 3,104 → 3,352 |
| 11 Fluent Autonomy | 8 vs 6 | 8 vs 6 | 7.5 vs 6.5 | 3,720 → 3,060 |

After each test the referees' shared fixes were applied, mostly restoring the author's lines the rebuild had lost. "Where This Could Be Wrong" moved from Chapter 11 to the afterword. Book order, references, easter eggs, art anchors and build tests all pass.

Not done, and worth the author's input first: Chapter 12 restructured around its four findings instead of the day-by-day log (it now shares material with Chapters 9 and 11, which point to it), and Chapter 5's long middle.
