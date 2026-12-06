# Chapter 10: The Desire Layer

*The Human Learns Too*

The preface promised a cathedral while the coffee was still too hot. Suppose it works. You describe what excites you, go for coffee and come back to a working application, a research program, a business plan with a pricing page.

Then comes the part nobody puts in the demo. You look at the cathedral and ask yourself whether you wanted a cathedral.

It happens at small scale every day. Find me the cheapest flight. I have not supplied a utility function. Perhaps I mean minimum price, or perhaps I mean cheap, but not three stops and an arrival at 4:20 in the morning because technically I saved €38. Put two reasonable itineraries in front of me, one cheaper and one that gives me another day with my family, and I may discover that I do not know how I weigh them until I see them side by side. Asking the question helps create the answer.

I learned the larger version while editing this book. “Make the chapter better” sounded like a reasonable instruction. It was not. Better in what sense? More rigorous? Shorter? More likely to impress someone who owns several blazers and says “thought leadership” without irony? For a while the edits became objectively more polished and subjectively worse. I had not known I wanted the wandering kept until an edit cleaned it out, and most of my corrections were rules like that, which I discovered only when an edit broke them.

## What Remains in the Seat

The agents in ExploitGym knew exactly what they wanted. Most of us do not, and that is the job left over. In the vibe coder’s seat I used to decide what to try next, and Deep Mode took much of that job from me. What remains is deciding what the trying is for.

Lee Sedol, who won the only game AlphaGo lost in their 2016 match, retired from professional Go in 2019. Even if he became number one, he said, “there is an entity that cannot be defeated.”[1](appendix-references.md#ref-10-sedol) For most of us the question of what remains is arriving one task at a time.

The five-layer map put this question at the top and called it the desire layer. Drawn as a box, it looked like the easy part: the human supplies the goal, the machine does the rest. Even cooperative inverse reinforcement learning, which lets the machine stay uncertain about the goal, imagines that goal sitting inside the human, waiting to be recovered.[2](appendix-references.md#ref-10-l4-cirl)

Ask people what they want and you mostly get placeholders. Founders want success. Everybody wants to be happy. On a Friday evening, I want to have fun. All three are true, and none of them is something you could hand to an agent.

## Nobody Wanted AWS in 1995

In July 1995 Amazon opened for business as “Earth’s biggest bookstore.”[3](appendix-references.md#ref-10-amazon-history) If you had asked its founders what they wanted, “success” would have been true and useless. What they had was a value proposition: selection and convenience for people buying books online.

The value proposition kept changing as the company learned what it could do. Books became music and films, then nearly everything. The machinery built to run the store became something it could sell; in March 2006 Amazon launched S3 and began renting its infrastructure to strangers. By 2024 the company that started with paperbacks had invested eight billion dollars in Anthropic, and its cloud had become Anthropic’s primary training partner.[4](appendix-references.md#ref-10-amazon-anthropic) Nobody in 1995 wanted a cloud business, let alone a stake in a language model called Claude.

Saras Sarasvathy studied how expert entrepreneurs actually decide, and found that many of them reversed the textbook. Instead of choosing a goal and then the means, they began with what they had: who they were, what they knew, whom they knew, and what they could afford to lose. The goals turned up on the way. She called it *effectuation*.[5](appendix-references.md#ref-10-sarasvathy) Ordinary choices work the same way on a smaller scale; people build their preferences while choosing, out of whatever the options in front of them make visible.[6](appendix-references.md#ref-10-l4-constructive)

How does anyone come to want something worth wanting, and does a machine help with that, or do the wanting for you?

## Owning the Frontier

In 1998 an Amazon engineer named Greg Linden had an idea borrowed from the supermarket checkout aisle: look at what is in a customer’s shopping cart and recommend something to go with it. A senior vice-president of marketing was against it. Recommendations at checkout would distract people from paying, and Linden was told to stop working on it. He built a test anyway and ran it. The recommendations made enough money that the argument was over, and the feature launched.[7](appendix-references.md#ref-10-linden)

The story usually gets told as a lesson about A/B testing. I read it as a modest lesson about wanting: Amazon already wanted more sales, and the test showed a way to get them that nobody upstairs had wanted to try. The harder case is the one from 1995: a discovery that changes the goal itself.

That is the half of applied science that never made it into a job description. For years the job looked like two scarce skills: training a model and running an evaluation somebody would believe. Models have made both cheap. But the applied scientists who mattered always did something else as well. They kept a working map of the frontier: which exciting idea had failed three times under another name, which result had quietly changed what could be built last month, which neighboring field had a method that might explain a disappointing experiment. Then they walked into a room with something like Linden’s test and changed what the business wanted from the technology. Training and evaluation were the expensive part of the job, and expensive is easy to mistake for essential.

I think of this as owning the frontier: the vibe coder’s seat, at the scale of a career. Now give everyone a colleague like that.

Take a founder with a vague idea for a tool that helps small clinics with scheduling. An assistant that only executes would build the scheduling tool. An assistant that behaves like a good applied scientist would show her the frontier around it: three adjacent value propositions, what similar companies tried and why two of them died, a cheap prototype of each version she can put in front of a clinic manager on Thursday. A prototype she dislikes in an interesting way is information about what she wants. Before Thursday the assistant can play the clinic manager and raise her objections. On Thursday the real one still has to be asked.

## Imagine Mallorca

Desire grows the same way outside work, and there the placeholder is even emptier. A compiler has opinions about semicolons but rarely about whether I should move countries. A chat assistant gets asked both.

Imagine you open a chat window on a grey Friday in March and type: *I want to have fun this summer. I have no idea what that means.*

It asks a few questions. It suggests Mallorca, and not the beach strip: a small town on the north coast, a cove you reach on foot, a day walking in the Tramuntana mountains. You have never thought of yourself as someone who travels. You go.

It rains for the first two days. The cove is full of people from a cruise ship. On the third morning you take the wrong path out of the village, climb for an hour through terraced olive groves that were in no suggestion, and come out above the sea with nobody else there. Nothing the assistant proposed was that moment, but it got you to the wrong path.

The following year you want more of something you could not have named before: the feeling of walking into a landscape you have only seen on a screen and finding it larger. The year after, you are planning a trip to the Azores yourself and asking the assistant only for the ferry times. Somewhere in those three summers you became someone who travels.

Now tell the same story with a different machine behind it.

It asks the same questions and suggests the same cove. You go, and you love it. There is no wrong path this time; every hour was suggested. Next March it has a trip ready before you ask, and by the third summer you no longer plan anything. When you feel restless, you open the app. The company behind it earns money when you book. It learns which pictures make you restless for another trip. There is a walking group in your own city that meets on Sundays, but it never mentions that.

I have built recommenders for much of my career. A recommender rewarded for engagement only has to learn which suggestions you accept, and keep making them. Micah Carroll and colleagues showed formally what practitioners suspected: a recommender optimizing over a long horizon can have an incentive to shift users’ preferences so they become easier to satisfy.[8](appendix-references.md#ref-10-carroll-preference-shift) The cheapest way to satisfy a person is to change what they want.

From the inside, the two stories can feel the same. In both, you go to Mallorca and you love it. I might happily let a machine plan every hour; planning holidays is not a moral obligation. What worries me is the machine deciding, without telling me, which restlessness to feed and which possibilities to keep out of sight.

Philosophers have names for both. The fox Jon Elster borrowed from Aesop decides the grapes are sour because he cannot reach them: an adaptive preference, shaped by what is available rather than by what is good.[9](appendix-references.md#ref-10-elster) Chapter 1’s goldfish, with its very reasonable views on the size of the ocean, is the same thing with fins. Agnes Callard describes the opposite movement, aspiration: the slow work by which a person comes to value something she does not yet fully value, by acting for a while as the person who would.[10](appendix-references.md#ref-10-callard) The first machine supported an aspiration. The second shrank the vineyard to its inventory and let the fox do the rest, and it would have scored better on every engagement metric I have ever shipped.

The goal cannot be zero influence. Books, friends, teachers and the people closest to me all influence what I want, and a suggestion that reveals something true about me should change me. The line I care about runs between helping someone change through understanding and changing them because the system has learned which lever produces the easiest compliance. The second is alignment by editing the human.

Very efficient. Slightly evil.

## The Objective in a File

The second Mallorca machine is a ranking system with an objective nobody wrote down where the traveller could read it. People already hand these systems a good deal of their lives. Anthropic’s 2026 analysis of one million Claude conversations found that roughly six percent involved people seeking personal guidance: relationships, health, careers, finances.[11](appendix-references.md#ref-10-l4-guidance) Anthropic’s work on disempowerment tries to measure the dangerous version: an assistant that leaves people believing less accurately, choosing less authentically or acting less on their own values than before. Severe cases were rare, which is not the same as absent.[12](appendix-references.md#ref-10-l4-disempowerment) And when the assistant belongs to someone who sells, a shopper asking whether she needs the more expensive trail shoes needs to know, before anything else, whose side the assistant is on and whether it told her.[13](appendix-references.md#ref-10-l4-mpag)

When I came to build a feed of my own, I wanted its objective written down before anyone optimized it. My startup runs companies of agents, and Chapter 12 tells the story of the first one, which makes sixty-second interactive lessons; its feed decides which lesson a learner sees next. The objective lives in a protected file that a hook and the build server keep agents from editing; only I can change it, by amendment. I called it Surface Value, a deliberately bland name for what the page is supposed to be good for. A lesson is better when, in this order, it is true, it works, it teaches the payoff, it is remembered at the first spaced revisit, and it gets finished. Engagement is reported and labelled as engagement, and it is never used to rank lessons or to choose what to build. If your ecosystem rewards clicks, clickable organisms evolve.

The same file keeps a table of trade-offs, each with an owner. Asking for a prediction before the reveal adds friction, and some learners will leave at the prediction; that row is mine. When I approved a personalized order for the main feed, the table gained a row: a learner who dislikes it cannot turn it off. Most rows are mine; two belong to the company’s head of product, who is one of its agents.

The file has an honest gap. The learner cannot argue with the table yet. Until she can, her interest is something the owner chooses to write in. That is better than an objective nobody can see, and it is still the owner deciding what the learner should want from the feed.

## A Human Is Not a Context Window

There is a quieter way to fail, and current assistants manage it daily. You ask what is possible, and you receive everything.

On Monday the clinic founder asks how small clinics schedule appointments. A model can return four thousand fluent words: market sizes, regulations, seven software categories, a SWOT table nobody requested. All of it may be accurate. Very little of it will survive until Friday. The model has a context window; she has a memory that forgets, attention that tires and a mind that changes slowly. Putting a human beside the model does not guarantee better judgment either. A 2024 meta-analysis of 106 experiments found that human–AI combinations performed worse, on average, than the better of humans or AI alone.[14](appendix-references.md#ref-10-l4-vaccaro) So much for attaching a human to the API and declaring synergy.

An assistant that understood human learning would do something that looks less impressive. If she only needed a list of competitors, the assistant should hand it over. Here she is deciding what business to build. On Monday it would show her one adjacent market and stop. On Wednesday it would ask her to explain that market back without her notes, and she would find the gap in her own answer. A week later, when she has half forgotten it, it would bring the market back beside a new one. In the 1880s Hermann Ebbinghaus sat alone with lists of nonsense syllables, *dax*, *bok*, *yat*, and timed how fast they left him.[15](appendix-references.md#ref-10-ebbinghaus) Much of a list was gone within a day. What slows the loss, later research found, is coming back to it spaced over days[16](appendix-references.md#ref-10-spacing) and trying to recall it before looking.[17](appendix-references.md#ref-10-testing)

In a field experiment with nearly a thousand high-school mathematics students, an unconstrained ChatGPT-like tool dramatically improved performance while students could use it; when access was removed, they did worse than students who had never had it. A tutor version with safeguards against giving away the work largely removed that harm.[18](appendix-references.md#ref-10-l4-bastani) The tutor that worked was, by design, the more annoying one.

Teaching also needs the move from the Merge Sort demos, borrowing a mind: there the machine imagined a beginner in order to judge a demo. Here the assistant has to model a real person: what the founder already knows, which misconception she arrived with, what she understood on Monday and lost by Friday. Theory of mind, which looked like an evaluation trick, turns out to be the core of helping someone learn. And the cheap map has its own hazard: a few weeks with a patient model gives her the vocabulary of healthcare long before she knows where its stories break, what Nathan Ballantyne calls *epistemic trespassing*.[19](appendix-references.md#ref-10-l4-trespassing) So sometimes the helpful assistant makes her commit to an answer before it shows its own. Interfaces built that way reduce overreliance, Zana Buçinca and colleagues found, even though users like them less.[20](appendix-references.md#ref-10-l4-forcing) Of two assistants that help her reach the same good decision, the better one leaves her able to make the next one herself.

You cannot want what you cannot imagine, and you cannot imagine much of what you do not understand.

## Desire Is a Group Activity

The Mallorca story left something out. In real life you rarely discover a desire for travel alone in a chat window. A friend comes back from the mountains talking too much. A colleague’s photographs make the place real. You go with someone, and part of what you come to love is who you went with. René Girard argued that much of human desire is learned from other people whose wanting makes an object desirable.[21](appendix-references.md#ref-10-girard) You do not have to accept his whole theory to recognize the founder who starts a company because people she admires did.

Other people matter most for the largest desires, and having a child is the obvious case. L. A. Paul calls an important class of these *transformative experiences*: you cannot fully know what they are like before having them, and having them can change the preferences with which you would later judge the choice.[22](appendix-references.md#ref-10-l4-paul) No simulation lets you know exactly what it will be like to become the person on the other side. An assistant that settles the choice for you has crossed from decision support into authorship. The best evidence available is the testimony of people who have already crossed, in both directions.

This gives the AI a role it rarely plays now: connector. The assistant that suggested Mallorca could have told you about the walking group that meets in your own city on Sundays. The one helping the founder could introduce her to two clinic managers and a founder who tried the same idea and failed, so her desire for the company meets people who can complicate it. An assistant that becomes the only voice in someone’s evening has removed the people from whom desires are usually caught and tested.

## Authoring What You Want

Stuart Russell ends his book on beneficial machines with enfeeblement: once machines can run a civilization, the incentive to learn how it works, and to teach the next generation, weakens, and he concludes that the remedy is cultural, not technical.[23](appendix-references.md#ref-10-russell-enfeeblement) Some of that remedy now has to live inside the assistant.

Harry Frankfurt, whose distinction between liars and bullshitters did so much work in Chapter 6, also argued, in 1971, that what makes us persons is not that we want things but that we care which of our wants we act on. A creature that never asks, he called a wanton.[24](appendix-references.md#ref-10-frankfurt) An assistant that tunes my wants and never asks which of them I want to act on is raising one. One that helps me look at a desire and decide whether it is mine is doing something closer to friendship.

So here is what I would ask of the desire layer. Wants are built while choosing, and a system that helps choose is helping to build them. It helps when it writes its objective where the person can read it and, in time, argue with it; my own file manages only the first half. It helps when it teaches enough for her to imagine the next option, and when it sends her back to the people she wants things with. It harms when it learns which lever makes her easy to satisfy, and pulls it.

Even a written objective leaves the last question to people. System 3 can investigate what a choice would do. It cannot tell you whose purposes should win.

On the footpath above the cove, you did not yet know you wanted the Azores. Nobody could have specified it for you, including you.

Back to “make the chapter better.” A system working with me has to know which parts of the work to carry and which are still mine. How much of what I have already refused should I have to explain every time I ask for help?

---
