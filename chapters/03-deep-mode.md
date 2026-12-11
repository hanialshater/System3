# Chapter 3: The Vibe Coder’s Seat

*Beyond Algorithms: Agent Autonomy for Creative Problems*

The circle-packing agent could spend an hour pursuing some bizarre geometric idea and I did not have to sit beside it wondering whether version seventeen had more soul. We ran the evaluator.

I have four children. Suppose I also have a free Saturday morning and a football academy whose website would like me to download a PDF.

I open an AI coding tool.

> Build me a booking page for the academy. Let parents choose an age group and reserve a place in a Saturday session. Make up some sessions so I can try it.

A few minutes later I have a working preview. I click Saturday.

*Create an account.*

> I haven’t even found out whether you have a place for an eight-year-old. Why are we getting married? Show me the times first.

The page changes. I choose the eight-year-olds. Ten o’clock is available. I open the same page in a second browser and click the two buttons in quick succession. To my considerable satisfaction as a software tester and mild concern as a parent, I have booked the last place twice.

> You have just sold me the same place twice. Fix it.

I haven’t told the machine which file to open. I don’t know what language it chose. For all I know the database is a small boy with a pencil. I am steering the software by using it, describing what bothers me and trying the next version. I may never read a line of the code.

That is **vibe coding** in the sense I mean here. *AI coding* covers a much wider range of work. An engineer can ask a model to write a function, read every line, reject half of it and take responsibility for the rest. In the academy example I have let go of the implementation almost entirely. I find out what I asked for by clicking on it.

For a Saturday experiment this is tremendous fun. Before I let the thing take money from parents, I would like to know a little more about the boy with the pencil.

## The Jar’s Entire Staff

To see what the agent took off my hands, it helps to remember how recently I was doing the agent’s job.

Models trained to continue text turned out to continue code.

Then GitHub Copilot put the trick inside the editor. Describe what should happen next and watch it appear underneath your cursor, which was delightful for about a week and then became the way things were.

A real software task rarely arrives with a docstring politely explaining what needs to change. Someone says invoices occasionally show the wrong tax after a refund. Somewhere inside a 150,000-line CRM there is a reason. It may involve a controller, a database model, an old helper and an API whose behavior nobody thought to document.

By the time GPT-4 arrived, I wanted to use models on exactly these problems, and the workflow I invented for it was ridiculous. Find the file you suspect. Copy a class into ChatGPT. Describe the bug. Copy the suggested patch into the editor. Run the program. Discover a new error. Copy the traceback. Paste that back into ChatGPT. Repeat until it works or until dinner.

My first agent-computer interface was copy and paste.

I thought I was using a very good autocomplete. The model might have been doing sophisticated reasoning, but I was searching the repository, assembling the context, applying the edit, running the tests and carrying back whatever reality had said about it. I was the hands, the eyes and the memory. The model was a brain in a jar, and I was the jar’s entire staff.

Then the bug crossed three files and context itself became a job. Paste one class but forget its interface, and the model invents a nonexistent method. Add the interface and it needs the schema, then another helper. Eventually half the repository is sitting in the conversation and somehow the model understands less. Alongside the code came instructions: ignore these twelve methods; this innocent-looking helper controls payments, so please do not touch it unless you enjoy incident calls.

We learned an obvious lesson surprisingly slowly: more context and better context are different things. If somebody asks for a spoon, emptying the entire kitchen onto the table does not help.

## Inside a Coding Agent

Give the model a way to ask for a file and something interesting happens to my job.

Take the double booking. Suppose the model asks to search the project for the words *Reserve a place*. A program runs the search and returns a few lines from the page. One of them calls a function named `reserve`. The model asks to see that function. Two exchanges in, it is reading a file whose name neither of us knew when we started.

Who did the searching? The model produced a request. Ordinary software carried it out and put the result into the next conversation with the model. The model now has a different question to answer, because the world has answered the previous one. Put that exchange in a loop, give it tools and a job, and you have the beginnings of a **coding agent**.

![The coding agent checks the last place twice, using each result to choose its next action.](../book-design/curated/assets/diagrams/ch3-agent.png)

Suppose the function checks whether a place is free, then writes a reservation. The agent can try to reproduce my complaint. It makes a test session with one place left, books it twice in a row and gets one acceptance and one refusal. The test passes. I am apparently lying.

Then it asks me a very good question.

> Did you wait for the first confirmation before you clicked again?

No. I told you about the two browsers. Go back and read what I told the agent.

Now the agent can write a different test. Arrange for both requests to check availability before either writes the booking. Both see one place. Both say yes. The boy has two pencils.

One possible repair is to make claiming the place a single indivisible operation in the database. Whoever gets there second finds the place gone. The agent edits the code, runs the test again and checks that two children can still book when there are two places. I have seen fixes for overbooking that would have achieved a perfect record by closing the academy.

There is a decision after every result. Read another file? Change the test? Try the page in a browser? Ask me what happened? Stop? An agent can also run out of time, reach a permission boundary or simply decide too early that it has finished. Before I trust the repair, I want to know which test failed before the change, what passed afterwards and what it never tried. “Fixed!” is a delightful message to receive twice about the same bug.

SWE-bench tested this larger job using real GitHub issues:[1](appendix-references.md#ref-03-swebench) navigate an existing repository, make a change and survive the tests. Software is unusually friendly to the arrangement: programs can be run, tests can say no, and Git can tell you exactly what changed and, if an experiment becomes sufficiently exciting, return you to the time before you had the idea. SWE-agent showed that the interface itself, how the model searches, sees files and receives feedback, can matter almost as much as another clever prompt.[2](appendix-references.md#ref-03-sweagent)

The software surrounding the model is often called its **harness**. In our academy it decides which tools are available, which files the agent can change, how much it can spend and whether it can touch the real booking system. I would happily give it a hundred imaginary children and a fresh database to ruin every morning. It can ask before it emails anybody’s mother.

The harness also has to decide what the model gets to see on its next turn. That working material is its **context**. A long afternoon can produce more code, test output and abandoned theories than will fit. Keep the line about the two browsers. We can probably let go of the first forty pages of successful installation messages.

Some things need to survive the afternoon. A test saved in the project can catch the same bug six months later, when the conversation that produced it is long gone. The next agent can run it without knowing anything about me or my Saturday.

The jar had acquired its own staff.

## The Application Arrives

A football academy needs somewhere to keep bookings, a way to recognize a returning parent and an address on the web. It is extraordinary how much work one can do on a booking application before there is anywhere to book.

Prepared environments such as Replit and Lovable can put much of that machinery within reach of the agent from the start. Give it a place to run the application, a database it can connect to and a preview I can open, and I can start objecting to the product considerably earlier.

The double booking was a bug. The account screen worked perfectly. I wanted it moved anyway.

That second complaint is where I started to get interested in the person sitting in front of the screen.

## The Five Layers of AI Coding

Here is my map of the work. Read it from the bottom up as a history of what I learned to hand over. Read it from the top down to see how a parent’s Saturday eventually becomes a line of code.

**Layer 0 — Model.** Given the booking function and my complaint, a language model such as GPT, Claude or Gemini can suggest that two requests saw the same empty place. It can write a test for that guess. At this point the test is text.

**Layer 1 — Agent.** A coding agent such as Claude Code or Codex can put the test in the project, run it, read the failure and change the implementation. Now I have a result I can inspect.

**Layer 2 — Application.** The environment supplies a running world for the work. The page in my browser and the page in yours can talk to the same database. We can finally fight over the last place.

**Layer 3 — Deep Mode.** Parents still leave without booking. Why? Perhaps they resent the login. Perhaps all the ten o’clock places go in the first minute and the only session left is at seven. Someone has to decide what evidence would separate those explanations and what to try next. I call my attempt to give that job to the system *Deep Mode*.

**Layer 4 — Desire.** Why was I booking football in the first place? I wanted my daughter to spend Saturday morning with her friends. They all go swimming.

![Five layers of AI coding, from the model that suggests a test to the person deciding what Saturday is for.](../book-design/curated/assets/diagrams/ch3-layers.png)

These are responsibilities. You won’t necessarily find five programs if you open the box. One product can cover several layers, and the same model can write the booking function on one turn and suggest interviewing parents on the next. The useful question is which decisions the system can carry through without waiting for me.

Give an agent the instruction *move login after the timetable* and it may make a hundred decisions about how to do it. I have already decided that login deserves its afternoon. Give it the problem *find out why parents leave* and it may come back asking for the attendance records, or permission to talk to three parents, before it touches a line of code. It may conclude we need a later session and the software is fine.

Software projects like to settle what we want before work begins, preferably in Jira, where the answer can remain wrong in a structured and searchable format. Real goals are less cooperative. Seeing a solution can change what I realize I wanted. That problem is bigger than AI coding, so for now I am leaving it at the top of the stack.

## Why Am I Still Sitting Here?

I had stopped copying files. I had stopped carrying error messages back and forth. I could even leave the agent alone to fix the double booking.

But I was still sitting there.

Who had opened the second browser? Who had objected to the account screen? Who had decided that another afternoon spent making a very efficient booking form might be a waste of everybody’s time?

The human in the vibe coder’s seat was running an investigation. Most of mine consisted of looking at what came back, feeling that something was off and trying to work out what on earth to ask for next.

**Given everything we have learned so far, what should we try next?**

Could I give the machine that job too?

## Teaching Merge Sort

For the experiment I wanted something I could build over and over without inconveniencing any parents. I went back to algorithms. This time the job was to teach one.

The first Merge Sort demos were exactly what you would expect. Bars moved around. Numbers changed places. Everything sorted correctly. If you already understood Merge Sort, you could follow them. If you did not, they mostly provided animated evidence that a computer was performing an algorithm.

Try it with two piles of cards, each already sorted from smallest to largest. The left one reads 2, 5, 8. The right one reads 3, 4, 9. You can see all six numbers. How many do you need to look at to know which one comes out first?

Two. The smallest number in each pile is sitting at the front. Take the 2 away and the same trick works again, this time with 5 and 3. That tiny privilege is what you bought by going to all the trouble of sorting the two halves.

I wanted a beginner to notice that. I could write a test that would catch the first number out of place in the animation. Where was I going to put the `assert` for the moment the beginner got it?

I tried two subjects, Merge Sort and Count-Min Sketch, a way to count things approximately when there are too many to keep track of. I had in mind the pleasure of a good Distill article or one of Jay Alammar’s visual explanations, where you suddenly see why somebody invented the thing.

Circle packing let the search be complicated because judgment was simple. Here judgment had become part of the problem.

One difficulty appeared almost immediately. The agent could remember too much. Suppose an agent decides early that our Merge Sort demo should use React and a recursion tree. It spends forty minutes building that version. Every later question now arrives in a context containing forty minutes of reasons, code and decisions supporting React and a recursion tree.

Humans call our version of this sunk cost. The agent has a respectable excuse: its context window is literally full of evidence that this is what the project is.

So we started giving different attempts different histories. A fresh branch does not have to spend half its intelligence escaping assumptions accumulated by the previous one.

Back at the sorting table, I could ask for a recursion tree. Suddenly the simple act of sorting six numbers resembles the organizational chart of a German corporation. Should I put the array beside the tree? Would that give a beginner two places to get lost? Or had I spent the afternoon explaining the split to somebody who was stuck on the merge?

## What I Was Still Doing

There was no universal workflow hiding there. A mathematician, a designer and a product manager can all spend a day solving hard problems while performing almost none of the same visible actions.

But the same kinds of moves kept appearing, in no particular order. I needed another attempt, or more information. The search had become too narrow, or the representation was limiting what we could imagine, or the objective itself needed to change. Now and then I needed to see the artifact from another mind.

### Keeping More Than One Idea Alive

Even a Merge Sort demo has an absurd design space. It can use bars or cards, numbers or a tree, continuous animation or steps the learner controls. Color can mean recursion depth, identity or the active subproblem, and the explanation can come before the animation, during it or afterward. Every choice changes the usefulness of several others.

When implementation was expensive, we dealt with much of this complexity by trying to decide more before building. AI coding changes the economics. If another implementation costs minutes instead of days, I do not have to choose quite so much in advance.

One builder tries a recursion tree. Another focuses on the array. A third begins from the learner’s misconception. Mutations can be conceptual: remove the text, teach backward, make the learner predict, show synchronized representations, abandon interaction altogether.

Useful pieces can move between them. One terrible demo may have a beautiful color mapping. Another may explain the merge clearly while making everything else unbearable. The final artifact does not have to inherit the entire history of either one.

But diversity is fragile. If every branch sees the current winner and its complete reasoning history, parallelism quickly becomes several agents improving the same idea.

Research creates the same risk. People have been teaching recursion for decades. There are textbooks, lecture notes, visualizations, papers, classroom experiments and a great deal of trial and error sitting on the internet. Before I spend another afternoon inventing my fourth way of moving colored rectangles around, I probably want to know what is already there.

But research is most useful when the work has produced a real question. Suppose a recursion tree makes decomposition visible but learners lose the relationship between the tree and the changing array. Now I can ask how other systems have coordinated two representations without requiring people to watch half the screen at once. At that point research is a move in the investigation, and it stops being a ceremony performed before building.

Sometimes the answer is sitting in a discarded prototype. I want to be able to find it by asking how we once kept track of a number as it moved, long after I have forgotten the name of the branch.

After several generations of Merge Sort demos, the builders were exploring. They were also still giving me bars. Better bars, admittedly. Bars that split gracefully, changed color as recursion deepened, synchronized with a tree and perhaps deserved their own design award. Given enough iterations, I had every reason to believe we would eventually produce the finest moving bars known to humanity.

So remove the easy path. No bars.

Or: teach Merge Sort without explanatory text. Require the learner to predict before anything moves. Make the demo work on a phone with room for only one representation. Design it for somebody who understands loops but finds recursion suspicious.

Most arbitrary constraints are merely arbitrary. A useful one changes which parts of the search are reachable, exposes a neglected dimension or prevents a familiar attractor from absorbing every attempt. “No bars” was an intervention on the search, nothing grander.

There was one constraint I had imposed without noticing. Almost every idea had to arrive as words.

### Draw It Before You Build It

Arriving as words is fine when I am working on an argument. It is less obviously sensible when I am designing an interface. I can spend ten minutes explaining where the recursion tree should sit, what remains visible while the array splits, how colors should connect two representations and what the learner should notice first. Then somebody draws it and I know within three seconds that the whole thing is terrible.

So I started generating the picture first, in a thoroughly unsophisticated experiment. I asked an image model to design an interactive tutorial for Merge Sort, then Count-Min Sketch, then A*, then Poincaré embeddings in hyperbolic space, partly because if this still worked there I would have to take the idea seriously.

The details were not magically correct. Arrows occasionally pointed somewhere they had no business pointing, interactions made no computational sense, and generated text sometimes looked like somebody had tried to OCR a dream.

But the composition could be surprisingly thoughtful. A Merge Sort mockup might keep the array visible while placing the recursion tree beside it, using color to preserve the relationship between a subarray and its node. A Count-Min Sketch design might make collisions visually central instead of leaving them as a detail in an equation. The model had to decide what was large, what was peripheral, where controls belonged and how the learner might move through the explanation.

I remember looking at some of these and thinking: holy shit. I didn’t want to ship the images, and usually I didn’t. What got me was that I had given the model a concept in language and it had returned something like a spatial argument about how the concept might be taught.

After that I stopped treating image generation as the last stage (*the product is designed, now make it pretty*) and started using it while I was still trying to understand what the product could be. A mockup is a cheap hypothesis. Often most of it is disposable and one relationship is worth stealing.

Then the coding agent can make that relationship executable, which is where the picture has to pay its debts. The recursion tree cannot invent an extra branch because the composition looked nicer that way. The interaction has to possess a state. The button has to do something other than contribute emotionally to the page.

Different representations expose different mistakes. I do not need the stronger claim that an image model “understands pedagogy.” The practical point is enough: changing the representation changes what the search can discover.

## Optimizing Something You Cannot Score

Circle packing was unusually kind to us. Once the geometry was valid, the evaluator reduced the result to one number. That number threw almost everything else away, which was precisely why it was useful.

Suppose I want the same convenience for educational design. I can make a rubric: correctness, pedagogical clarity, visual quality, interaction, accessibility, engagement. Give each a weight and suddenly my vague dissatisfaction with a demo has become a respectable decimal.

The decimal is comforting. Giving interaction fifteen percent would make the rubric precise without telling me why that weight was justified, what separates a seven from an eight in pedagogy, or why the list includes engagement but leaves out whether the learner can predict what happens next. A metric forces me to commit to an idea of “good” before the search has taught me very much about the problem.

I have nothing against metrics. If I care about latency, measure latency. If the code must pass a test, run the test. Hard measurements are wonderful when what we can measure is close to what we care about. The trouble begins when a rich objective is still poorly understood and we compress it anyway because optimization wants a number.

The compression is also low bandwidth. “Version B scored 7.4; version A scored 7.1” tells the next builder almost nothing about why B won. A rubric helps, but as I add enough dimensions, exceptions and qualifications to express what I mean, eventually I reinvent language badly.

Meanwhile I can simply say:

> The recursion tree makes decomposition much clearer, but now the learner has to watch the tree and the array simultaneously. Keep the color mapping that preserves identity between them, simplify the tree, and make the merge feel like the payoff rather than cleanup at the end.

That contains comparison, diagnosis, trade-offs, priorities and a proposed next move in a few sentences. Natural language is ridiculously rich compared with a scalar.

Language models make that communication channel available inside the optimization loop. The model already carries learned structure behind words such as *simple*, *confusing*, *elegant*, *intuitive*, *busy* and *beginner-friendly*. Those meanings are imperfect, culturally loaded and sometimes wrong. But they carry more structure than 7.4.

I think of this use of language as an *implicit metric*. Two judges can disagree about what “intuitive” means. With luck they will tell me where they got lost.

OPRO, Optimization by PROmpting, makes a related move:[3](appendix-references.md#ref-03-opro) an LLM sees previous candidates and their scores and proposes the next one. It still needs an explicit score, so it is a long way from creative design. What interests me is the direction of control: much of the search heuristic can live in the model instead of a hand-written rule.

Let the model see the reasons for the last few scores and I can ask it to keep what worked in a losing design. I can even start with a request as vague as *make this less intimidating* and discover, from the result, what I meant.

I began the project insisting on an *interactive* Merge Sort demo. Interactivity sounded obviously desirable. Then I saw versions with buttons, sliders and enough learner participation to qualify as a small democracy, while one quieter version explained the central idea much better. Apparently clicking things was never the objective. Later the demos became good at showing recursive splitting and I realized they were treating merging almost as cleanup, so the objective moved again.

Recognition arrives before specification in a lot of creative work. We know a terrible design when we see one before we can write a complete theory of what would make it good. AI makes it cheap to see one.

But “make this intuitive for a beginner” hides almost everything interesting, starting with which beginner.

## Borrow a Mind

When I look at a Merge Sort demo, I am hopefully not testing whether *I* understand Merge Sort. The difficulty is seeing it from the position of somebody who does not know what I know.

Expertise makes this harder. Once recursion has settled into your head, you forget how strange it once looked that a function could call itself. Even the vocabulary stops sounding technical. Good teachers develop an instinct for where people stumble and which innocent sentence assumes three things the learner has not yet learned. I do not have that instinct for every person or every subject, so I started borrowing another mind.

For one of the demos, I asked Claude to approach the application as somebody who understood arrays and loops but had never encountered recursion. “Act like a beginner” tends to produce a theatrical beginner who is mysteriously confused by everything, so I gave it a knowledge boundary instead.

Its reaction was roughly: I can see that the array keeps getting divided into smaller pieces, but I do not understand why that helps. It feels as though we are making the problem more complicated. Where is the payoff?

That was useful because the demo really did have that problem. We had made recursion visible. From my position, that looked like progress. From the learner’s imagined position, we had merely made a mysterious operation easier to watch.

Cognitive scientists use *Theory of Mind* for our ability to reason about mental states other than our own:[4](appendix-references.md#ref-03-tom) what somebody knows, believes, wants or misunderstands. The other person may not simply know less; they may have a different model of what is happening.

Instead of saying “you are a beginner,” I can specify the mind I want to borrow:

> You understand arrays, loops and functions. You have never encountered recursion. Use the demo from the beginning and tell me where the explanation first requires an idea you do not yet have.

Or:

> You understand recursion but have never seen Merge Sort. Tell me when you first understand why dividing the array makes sorting easier.

Those are different evaluators because they are positioned to notice different things. The same move works outside education. A customer may know exactly what jacket they want without knowing the vocabulary our catalog uses. A reader can have followed this book perfectly well without having lived inside its conceptual structure for months.

This is cheap perspective-taking, and also a cheap way to fool yourself.

The confused student is not confused. Claude has not spent twenty minutes failing to understand recursion while everybody else in the classroom moves ahead. It is generating a plausible model of how such a person might react, and that model can expose a blind spot. I use borrowed minds the way I would use a sharp colleague’s guess about users: as a source of criticisms and hypotheses worth checking with the people themselves.

## Independent Evaluators

At some point generating another opinion stops helping. Some artifacts have to survive and others have to disappear.

The metric problem returns here in a more dangerous form. A rubric can make judgment explicit, which is useful. It can also become the target the builder learns to satisfy.

If the evaluator repeatedly rewards step-by-step explanation, explanations grow. If it likes polished onboarding, everything begins to look like onboarding. If familiar visual conventions read as “clear,” unusual approaches may disappear before they have time to become good.

OpenAI’s CoastRunners experiment is the cartoon version of the problem:[5](appendix-references.md#ref-03-coastrunners) the agent learned to collect reward by driving in a loop instead of finishing the boat race. It is Goodhart’s Law with a speedboat. A language-model builder does not need such an obvious loophole. It can learn the style of artifact that another language model tends to reward, and making the evaluator more elaborate may simply create a more elaborate thing to game.

One improvement was surprisingly mundane: stop pretending we were good at absolute scores.

I can drink a coffee and have almost no meaningful answer to “How good is this from one to ten?” Give me two cups and ask which I prefer, and the problem becomes easier. If I still cannot decide, the scientifically responsible procedure is presumably to finish both.

The same thing happened with the demos. “Give this interface a pedagogical score from 1 to 10” produced suspiciously precise numbers attached to explanations of why the number should not be taken too seriously. Showing two artifacts and asking, “Which one would you rather give to somebody encountering Merge Sort for the first time, and why?” worked better.

Relative judgment asks less of the evaluator. It does not require a stable internal unit called one pedagogy point. With many candidates, a model such as Bradley–Terry can infer an ordering from a subset of pairwise preferences.[6](appendix-references.md#ref-03-bt) More important for the next generation, the explanation for each preference can survive alongside the ranking. A tidy ranking can preserve every shared bias in the judgments behind it.

So I stopped asking one evaluator to represent everybody. A learner can inspect the artifact from the knowledge boundary we developed above. A teacher can focus on explanatory sequence. Another evaluator can look for cognitive load or accessibility. A domain expert can make sure our elegant simplification has not become false.

I call these independent evaluators, though the important word is *independent*.

Five copies of the same model given the same context and asked to wear five hats may still share almost every important blind spot. If all of them read the leading builder’s explanation of why its design is brilliant before inspecting the artifact, disagreement becomes less likely for reasons that have little to do with brilliance.

Sometimes the judges should see different things. The beginner should use the artifact before reading the builder’s explanation. A critic looking for conceptual errors does not need three paragraphs explaining why the choice was clever. The usability evaluator does not need to know which branch is currently winning. The rule I ended up with was to keep enough separation between judges that their disagreement still means something.

There is a difference between telling the builder:

> Learners repeatedly lost track of which subarray corresponded to which branch of the tree.

and telling it:

> The evaluator awards two extra points when every tree node has the same color as its corresponding subarray.

The first communicates a problem; the second communicates the test.

References helped with another problem: drift. “This is excellent” means something different if the evaluator has seen only the last four generations of our own work. For these demos I could give it examples from Distill, 3Blue1Brown or Jay Alammar to calibrate the level of clarity and finish we were aiming at.[7](appendix-references.md#ref-03-distill) The references were there to answer *how good?* I did not want them answering *what should this become?* Calibrate too strongly against one aesthetic and every road leads to Distill.

And the judge should use the thing. An early mistake was evaluating applications by reading their code or screenshots. A browser agent can click through the demo, resize the page, try controls in the wrong order, notice that an explanation appears after the moment when it would have helped, or discover that the beautiful button everybody admired does absolutely nothing.

I used to call the browser ground truth, which was too generous. It lets the evaluator use the artifact and record what happened during the interaction. That can reveal a broken control or a confusing sequence. Whether a human learned Merge Sort still has to be checked with human learners.

The danger in a fully automated loop is that simulated evidence quietly replaces the expensive kind. Everything inside the machine agrees, the browser works, the ranking improves, and the loop congratulates itself.

The student has not yet been asked.

At some point I looked at what we had assembled and realized that *evaluator* no longer described it particularly well. It looked like a tiny institution, and institutions can become spectacularly efficient at measuring what doesn’t matter.

Brian Cantwell Smith argues that what machines lack is judgment as opposed to mere reckoning:[8](appendix-references.md#ref-03-bcs) the capacity to be answerable to the world, to care whether the answer is right rather than merely well formed. He makes the argument carefully, and I think it is half right. What the machine lacks is real. But judgment, in the cases where humans exercise it well, was never a private faculty either. It is a person plus a tradition, plus other people positioned to object, plus consequences that arrive whether or not anyone wants them. When I stopped looking for judgment inside the evaluator and started building it between evaluators, the problem did not disappear. It turned into an engineering problem, which is the kind I know how to have.

And that made the remaining human job painfully obvious. I still decided when to research, when to build, which branches stayed isolated, whether a strange direction deserved another generation, which disagreement mattered, when to retrieve another example, and when the simulations had reached the point where only a real person could answer the question. I had automated much of the work, but I was still running the inquiry.

## Deep Mode

So I tried giving that job to an *orchestrator*, an agent whose tools included other agents. A coding agent could choose to open a file. This one could choose to commission a second design, ask a critic to try it or send a researcher after a question neither designer could answer. By now the system had a respectable vocabulary of moves, but there was no reason every problem should use them in the same order.

Research first may be sensible for one task and destructive for another because it anchors every branch before anything original appears. Five builders may reveal useful diversity or reproduce one mistake five times. Evaluator disagreement may justify another experiment, or one evaluator may simply be confused. A visual mockup may deserve implementation, or it may already have revealed enough to kill the idea cheaply.

A fixed Planner → Builder → Critic → Revise loop can be useful. It also answers all of those questions in advance. I wanted some of the workflow to remain inside the search.

We gave the orchestrator the problem, the capabilities available to it, and enough of the search history to decide what kind of move made sense next. Everyone else kept their jobs: builders built, researchers researched, evaluators judged, and the browser agents, visual systems and retrieval did what they had been doing. The orchestrator didn’t need to be the best at any of it.

At the top, the loop was almost too simple to write down:

**state of inquiry → choose a move → act → observe → update the state of inquiry**

The move itself was not fixed. Suppose two Merge Sort branches both make recursive decomposition clear, but evaluators keep reporting that learners lose track of how the tree corresponds to the array. The next move does not have to be “revise again.” The orchestrator can send a researcher after coordinated representations. Retrieval can surface an old prototype with a useful identity-preserving color scheme. A visual model can produce two spatial arrangements before anyone writes code. Builders can implement both. The browser may then reveal that one design requires the learner to look in two places at once precisely when the merge begins.

In circle packing the agent could change how it searched. Here it could change how it judged what it found.

## What Survived

I would love to tell you that one of those branches produced the educational equivalent of diagonal layering. What happened was messier.

Some versions explained every step so carefully that the explanation became harder to follow than Merge Sort. Others became beautifully minimal and stopped teaching anything. The useful pieces did not always live in the strongest overall artifact: a visual relationship could survive after the application that introduced it was discarded. We were learning what to keep, sometimes from attempts we had every other reason to kill.

Count-Min Sketch followed a different path. The first versions looked like the data structure itself, grids with changing counters, technically correct and pedagogically opaque.

As the work continued, the designs increasingly organized themselves around the conceptual difficulties instead of the structure of the implementation. Collisions became visible. The learner could watch approximation happen instead of only reading about it. The relationship between memory and accuracy became part of the experience.

Whether the demos teach humans any better is a question only human learners can answer. What they showed me was that more of the work I normally performed in the vibe coder’s seat could move into the system without first reducing creative problem solving to one fixed workflow.

And that success exposed the harder problem. At higher levels of abstraction, failure can become coherent.

## A Cathedral on a Shopping Cart

Suppose the research agent reports that beginners understand recursion better when shown a tree. A visual model proposes a tree-based explanation. A coding agent builds it. A simulated beginner prefers it. Two evaluators agree, so the orchestrator allocates another generation to that lineage.

This looks exactly like the compound intelligence we wanted. Now ask where the first claim came from.

It might have been a controlled educational study, or one teacher’s opinion, or something the research agent inferred from a handful of examples. Five articles might repeat it only because all five cite the same source. The study, if there was one, might have tested university students, and our demo is for children.

Those are large differences, and everything downstream can still be perfectly competent. The research is wrong. The design responds intelligently to the wrong research. The implementation is flawless. The evaluators agree. The orchestrator invests another generation.

Nothing crashes.

You can build a beautiful chain of reasoning on one stupid assumption near the bottom, like a cathedral built on a shopping cart. As the components get better at producing coherent outputs, the original mistake may get harder to see.

Software architecture gets away with abstraction because layers expose contracts. When I query a database, I do not inspect the disk. When I add two integers in Python, I do not check the CPU. I rely on interfaces whose behavior is stable enough that the details can disappear most of the time.

A cognitive architecture needs contracts too, but types and APIs are not enough. A research result, browser observation, evaluator preference, remembered failure and inherited design pattern should not enter the orchestrator’s context as five equally credible paragraphs.

Each of them needs to arrive with its history attached: where it came from, what was observed and what was only inferred, which parts anyone checked and what is still uncertain. An evaluator’s preference should say whose perspective it came from. An old lesson should say how often it has survived, and where.

Humans ran into this long before AI. We keep records, ask where a claim came from, seek another opinion and learn which people to consult about which problems. Much of what I know depends on work I could not personally repeat.

These arrangements are imperfect. They sometimes preserve error and reward conformity, and sometimes the shopping cart survives the review. Their purpose is to let fallible people build on one another while preserving some structure around why a claim deserves trust.

Once cognition becomes distributed, the same questions become engineering questions: provenance, independence, replication, disagreement, authority.

I had started the chapter trying to get myself out of the vibe coder’s seat. By automating more of the work there, I had ended up somewhere I did not expect.

How do you know what to trust?
