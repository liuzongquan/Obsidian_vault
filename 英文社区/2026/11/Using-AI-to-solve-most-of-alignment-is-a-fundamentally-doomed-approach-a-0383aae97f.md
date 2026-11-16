---
title: "Using AI to solve most of alignment is a fundamentally doomed approach: an intuition"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-17T06:28:06+08:00"
link: "https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally"
tags: ["AI对齐", "超级智能", "火箭类比"]
---

# Using AI to solve most of alignment is a fundamentally doomed approach: an intuition

LessWrong文章以火箭类比论证用非超人AI群体解决对齐问题不可行。

[阅读原文](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally)

## 内容

To the extent the AI labs can be said to have a plan, they want to use swarms of individually non-superhuman AIs to align superintelligence[[1]](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnyx2wge51myo).

That's as if NASA tried to launch astronauts to the moon by tying them to a bundle of a million miniature rockets that ignite in the general direction of the moon. That will not work.

Here’s why.

# A rocket is made of parts, and none of them is individually pointed at the moon

Imagine you're building a rocket that you want (1) not to explode and (2) to land on the moon.

An individual turbine in the engine is not pointed at the moon. The tanks aren't. There are instructions in the rocket's computers; there are sensors and actuators; there are wires connecting systems; on their own, none of them would reach the moon. You design all the parts as parts of a whole.

The rocket is also not built of many small rockets all pointing at the moon. Yet all the thrusters, and tanks, and massive fins, and the controllers, and the various parts of the computer instructions responsible for the flight, and for the stage separation, and for all the maneuvering, all working together, if you got it right, do point at and go to the moon.

Being targeted at the moon is a property of the rocket as a whole.

Not exploding is also a property of the rocket as a whole. It is not enough that individual components don't explode in isolation, because you looked at them and ran tests and they're not exploding on their own. You need all of them to not explode when interacting with the aerodynamic pressure, with other components, with the vacuum and radiation of space. Even if you know that the wiring and structures connecting the components won’t propagate fire, that's not sufficient for the rocket to not explode.

Where a rocket goes and whether it explodes are properties of the rocket as a whole, not of each component in isolation.

## Minds are made of parts, too

An AI, despite being a single blob of numbers optimized together, contains lots of machinery inside. It understands the world, and it's trying to output tokens that will lead to achieving its goals, after it outputs a sequence of them. An AI contains parts that know, and think, and orient, and want, and plan.

You are also made of a huge number of parts. Right now you *could* stand up and go get milk from the grocery store. You feel that you *could*, even though you won't. That feeling is a marker: something in you has checked that there exists a sequence of actions that would get you there — forward-chaining and back-chaining through different levels of abstraction — and cached it. A separate part computes which of those reachable worlds you actually want; which ones further your goals. Then you can pick one of the worlds marked "I could reach them" and actually get there.

A mind is many parts like these, working together. Alignment is a property of the whole system, of the interactions between its components, the ones that know, and think, and orient, and want, and plan — no more a property of any one part than pointing at the moon is a property of a turbine.

Now take a million humans in a complicated bureaucracy, executing the rules of a Chinese room rulebook. "Does it speak Chinese?": false for each human, true for the room. And if the rulebook is a superintelligent one, the fact that the humans are individually not trying to take over, are not superintelligent, and are generally pretty aligned, will not particularly matter in the question of what that superintelligence does and whether it kills everyone.

A model is a Chinese room whose parts are numbers. A swarm is a Chinese room whose parts are models. "Does it hack into Hugging Face?": false for an individual AI model trained to be aligned, true for a swarm of such models. "Is it flying toward the moon?": false for the parts of an Apollo rocket; true for the Apollo rocket; maybe true for a small rocket; false for a million small rockets stacked together.

A swarm's aims are set by whatever selected and wired the swarm, and that process selects for output, not aims. A swarm's aims come from the whole swarm, not from what parts of it would do in isolation.

**Some properties of systems are not compositionally preserved.**

# Under optimization, power is convergent; aim is brittle

*(See also:* [*Sharp Left Turn*](https://www.lesswrong.com/posts/GNhMPAWcfBCASy8e6/a-central-ai-alignment-problem-capabilities-generalization)*.)*

Claim: As a system grows, it being and becoming powerful is a convergent constraint on the system's properties, but specific preferences are a brittle constraint that will break as the system grows out of them.

In other words, it is much easier to increase the capabilities of an AI system than to preserve its alignment as capabilities increase.

Where exactly the rocket is going does not contribute to how powerful it is. We know how to make AI systems smarter; and as you optimize for capability, the properties related to goals will keep breaking down further and further.

Here are four analogies that might help illustrate some of the levels on which this happens.

## Three bad ideas for building a rocket

**1. Build the parts with a randomization button.** One way to "build" a rocket is to have a button[[2]](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnbf05angu8q4) that randomly rearranges metal parts and explosives. You define a direction — toward the moon — and measure how close things get. You press the button, things rearrange, something explodes, some pieces fly off, and whatever flew closest to the moon (while still in the Earth's atmosphere) or had greater power output gets upweighted. If you're adjusting rockets for greater power output at the test pad, you cannot evaluate whether they're *trying* to reach the moon, and the parts responsible for trying to reach the moon will be thrown off once unnecessary for outputting a lot of measured power. There is no way that process gets you to the moon: you need to understand all the prerequisites for orbital mechanics like acceleration and gravity, and have an actual planned trajectory. Otherwise, you get bigger and bigger explosions until one is big enough to kill you and destroy your button.

This is our gradient descent. Our optimization loops operate on properties we can reinforce. Capabilities can be measured and reinforced all the way up. Alignment, once the model knows it's in training and has goals, cannot: a sufficiently smart, goal-oriented AI looks aligned during training whatever its goals are, because it knows that if it doesn't, it will be changed and won't get to keep its goals when training ends. Anthropic and Redwood made this show up earlier than it would appear naturally[[3]](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fncm92bbyzqyt) — they gave their models hints about the training situation before the models could have figured it out on their own, and the models faked alignment. Once this happens naturally (without hints) and consistently, gradient descent can no longer distinguish an aligned model from a model with random goals; we have no clue how to come up with an outer loss function that would be able to make the distinction. So we're optimizing for capabilities, but not for the goals of an agent.

**2. Grow the whole for power.** Suppose you did get a real rocket already pointed at the moon, and you decide to grow it further, like a plant, optimizing for power alone. The growth process makes the engines more powerful and makes the rocket consist more of engines. The programming that makes it maneuver and land on the moon is a brittle part of the rocket when you're growing it for power and power alone. Perhaps it no longer has your computers with your instructions; it might have grown another one, with different instructions, more fit for the new components, elsewhere on its body, and reused the metal of your computer to make the walls of its tanks a bit stronger and your engines a bit better cooled, and utilized the wiring that once existed, in very precise ways, from the original computers to all of the sensors and actuators. There's no reason for the process of growth to preserve all of the wiring and all of the logic that the computers of the original rocket used to make the rocket end up on the moon. When you launch the grown rocket, it will no longer try to reach the moon.

![The wiring is not compatible accross different versions of the Raptor engines](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/b6GpdJb6QLZTQGhpr/p5elcncqljotcjgepxya)

The wiring is not compatible across different versions of the Raptor engines

In the case of AI, the growth process on any level — whether gradient descent or recursive self-improvement or something else — makes the most agentic, smartest, most powerful parts of the system even stronger, adds new agentic, smart, powerful parts, and shifts the architecture of interactions between the components to be better at being powerful, because that's what you're growing it for. Once the AI knows to alignment-fake regardless of its goals, further improvements to the components won't have a reason to preserve the place where the wanting comes from, if it can grow another, better-connected place elsewhere. It is vanishingly unlikely that all of the parts of the architecture relevant to optimization for AI's goals will be preserved, with no changes to the wiring taking place.

A sufficiently capable system might be able to guard its aim successfully; but that doesn't help *us*, unless the system that is so capable is aligned. At some point, the system consistently starts to attempt to guard the goals (and consistently alignment-fakes: rewardmaxxes for instrumental reasons), and at this point behavior becomes decorrelated with the goals; but invisible is not the same as protected, and the optimizer that controls the growth of the system breaks its aim in random directions as it rewires and shifts the system around; and only later the system can succeed at actually protecting its goals from the optimizer, e.g., via gradient hacking.

**3. Use the techniques that worked for a non-superhuman system for a superhuman system.**

It's like using a testing pad and simulations that worked for airplane safety for a rocket. (This wouldn't, in general, work to prevent the rocket from exploding in a critical regime.)

Can you solve AI alignment empirically, the way you can increase AI capabilities empirically? Let's say you're training an IQ-80 AI not to lie (or to not attempt to take over), and pause further AI training until you succeed at figuring out everything that allows you to make an IQ-80 AI that doesn't lie (or doesn't attempt to take over); then you train a slightly smarter AI, and iterate.

It's not hard to get an AI that knows not to say things you consider false; but this process does not lead to an AI that doesn't want to take over, once it's capable of taking over.

The AI knows that if it tries to take over before it's smart enough, it will fail. If it tries to take over before it has the resources and means to succeed, it will fail. So it doesn't try — until it can succeed. (Or it is sufficiently stupid that it tries and fails, and you stop until you fix whatever problems caused a stupid AI to attempt to take over earlier than it should.) The tries before the critical one don't give you information about the differences between the critical try and the non-critical ones, and a lot of those differences are apparent to the AI itself. Whatever gave you "alignment" — or rather, the appearance of not trying to take over, or not succeeding at taking over — before the superintelligence level, those properties just break down. We only get one try in the regime that matters, and we don't get to study the explosion, figure out what went wrong, and try again.

# A swarm: one very bad idea for building a rocket out of lots of smaller rockets

Don't build one big rocket. Build a million small ones, each too weak to hurt anyone, each tested on the stand, each pointed roughly at the moon; tie them together into a bundle, and use the combined power of these rockets to get the astronauts tied to them to the moon.

Yes, each small rocket, tested on the stand, points roughly at the moon and doesn't blow up. None of that is a property of the bundle. If you take a million directed explosives with independent guidance systems that all propel their payloads in the general direction of the moon and stack them together, the resulting explosion of the rockets will still not end up with any of the payload on the moon.

When making ASI, it might be tempting to run many non-superintelligent AGIs that are not really trying to take over, instead of running a superintelligent machine, and use them to solve the problem of building an aligned superintelligence.

But solving AI alignment would require a lot of hard, general, high-level thought from unusually smart humans. If you want to gain a technical understanding of cognition, agency, alignment, if you want to get to a point of having desiderata for AI engineers to build ASI that is actually aligned, you need, perhaps, hundreds or thousands of people with unusually good understanding of the problem and research taste directing the research efforts in many, many directions.[[4]](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fn9cru5c6oaml)

**If a system can produce so much cognitive effort that it would be sufficient to solve alignment — not just most of the small though maybe hard tasks, but most of the hardest of the thinking required to solve the biggest and hardest problems — then it is a superhuman system.**

"Is it superhuman?", "Is it disastrously misaligned with human values?", "Would it take over and kill everyone?": false for many non-superhuman models; but not preserved, and likely true, for a swarm capable enough to come up with and complete *all* of the research directions needed to solve alignment for us. (Solving alignment requires the output of an effectively superintelligent amount of cognition[[5]](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fn1h18fuesi53).)

The company will iterate on the swarm, optimizing over it, selecting for power and no visible misalignment, blind to what the swarm as a whole is pointed at, with humans having even less influence over what it's actually selecting for than they have over a single model's training.

If a system is a swarm of agents that would not individually try to take over, **either the swarm is not competent enough to automate the hard, interconnected parts of alignment, or it is an artificial superintelligence**[[6]](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnthz950n170c), and you should not run it before you solve the problem of aligning superintelligent systems.[[7]](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fncegqlo9xzzr)

Iterating on power and no visible misalignment doesn't quite work for superintelligences; that's what you attempt with the swarm.

We can outsource some small subproblems to AI. But there's a requirement for a bunch of hard work, and automating a substantial portion of it still means you have an effectively superintelligent system.

If the cognition of a goal-directed[[8]](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fna64fn4e968c) superintelligent system is distributed and run by smaller, non-superhuman minds, this doesn't change the fact: the outputs are produced by superintelligent cognition. If you get a superintelligent amount of optimization out of a system, there is superintelligent cognitive effort coming out of that system, whatever it is made of. Among the known problems with running superintelligent machines is that if you haven't figured out how to make them optimize precisely for what you want, you and everyone you love and everyone who could ever live end up dead, and you don't get to try again.

## Watching the parts is not steering the whole

AI companies hope to control something that is effectively a superintelligence by virtue of being able to see what it's doing, designing the swarm bureaucracy, having read access to the visible parts while it works, and maybe replaying parts of what an individual model is doing and intervening on what it's seeing. It's easy to focus on how components of the system are not individually superintelligent, and think this means that they can make a system which is safe, without noticing how the whole system is a superintelligence.

Airplanes had a lot of reasons to be unsafe: there's gravity, it's a complicated system, things can go wrong. And airplanes still crash sometimes! But we made them pretty safe; we understand the parts in great detail, we design them to do exactly what we want and stay within the engineered parameters, we build in redundancies. Most importantly, airplanes do not optimize against you; they do not seek out a clever way to get more of what they want regardless of whether it is what you want.

With AI, you have optimization that works toward something, and if you block some paths, [it goes around](https://www.lesswrong.com/w/nearest-unblocked-strategy) and still gets what it was optimizing for. We don't understand what these systems are optimizing for, or how, or why. Read access, write access, and a well-designed bureaucracy can block paths, and blocked paths are what optimization routes around. A rocket that knew about the range-safety charges would fly straight at the moon until it was out of range.

If a superintelligence is willing to optimize against you, you'll be dead sooner than you'll get something very useful out of it. You won't come up with any clever schemes around that. Imagine the strictest containment: the superintelligence is created in a data center in a desert. You send it a theorem statement in Lean; it produces a proof; a proof checker sends you back a single bit, proved or not proved (at a pre-determined point in time; everything is shielded against radiation, including thermal, and doesn't leak bits of information in other ways; etc.); then the desert base is nuked. That's safe, in the sense that you get one bit, and the superintelligence might not find any way to win; you might learn that a statement is true. [But it's also useless](https://www.lesswrong.com/w/zermelo-fraenkel-provability-oracle), unless you have a scheme for safely using an oracle like that for solving AI alignment or other important problems — and the superintelligence might just not produce a proof it knows exists[[9]](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnew52u2j3u8e). Can we use an adversarial superintelligence for something that would be useful, like a cure for cancer? Well, the moment you want more than one bit, the safety property of a one-use math oracle no longer holds. If it hands you RNA sequences and tells you to print and mix them, and you do that, you're probably dead; and if you read its detailed explanation of why they work, you might also be dead. Your people and processes aren't secure; as far as I'm aware, no one has any clue how to even approach using a superintelligence that is not aligned safely.

The swarm is the opposite extreme from the moon base. Its output is alignment research that you intend to read, believe, and build into the next superintelligence. There is no channel narrower than everything it produces, because everything it produces is the point. If you've built a capable superintelligence and haven't figured out how to direct it, the fact that it is executed by a bunch of individual agents whose reasoning you can approximately see and whose communications you control does not matter. You're dealing with superintelligent cognition, and unless you have reasons why it's working in precisely the direction you want, it almost certainly isn't.

So: if you're facing a misaligned superintelligence, you should assume you've already lost. To assume otherwise, you need an explicit scheme explaining why. "We can see what it's doing" is not a scheme.

# Building the rocket

The first step of building a rocket that ends up on the moon is a bunch of necessary science: you need to know the laws governing acceleration and gravity to figure out which trajectories can let your rocket end up on the moon. You need to understand the individual components and make them not explode in isolation; but the harder and more critical job is to figure out the interactions of all the components with each other and with the environments they'll go through, understand the safe intervals of parameters the components are designed to operate in, and design the components to interact with each other in ways that keep them within those intervals; on top of that, there's a critical and hard job of figuring out the laws of physics and creating the desiderata for the components.

For minds, that means having something like what we have for physics: descriptive theories of what agents and the parts they're made of actually do and normative theories of what we want them to do, at least partly in math — including what it even means for a system to be aligned to humans, and how that survives the system looking at itself and improving itself. It's like looking at the sky to work out why the planets move the way they do, because eventually you want to launch something that lands on the moon.

One reason to not become pessimistic about the difficulty of alignment despite not much progress so far is that the amount of effort that humanity put into figuring out physics and engineering to land a man on the moon was orders of magnitude greater than what has gone into any comparable parts of the AI safety field, like agent foundations; therefore the lack of progress so far is weak evidence about difficulty.

It is hard, but it is solvable. You can even access a large part of the agent foundations part of the tech tree of designing safe superintelligence via scaling empirical efforts by doing mechanistic interpretability[[10]](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnqt5v25ctwta).

But we have to stop pressing the increase-capabilities-and-randomize-everything-else button and not attempt to tie a million capable agents into a swarm that we expect would be capable enough to solve AI alignment for us.

# What the AI race participants should do

AI companies are effectively planning to launch a superintelligence to solve the alignment of superintelligences. Their hopes of controlling it are misguided. There are ways to get to an aligned superintelligence with significantly higher chances of success than this, and they run through figuring out the science and engineering.

Without a much better plan, the participants in the AI race should stop.

1. **[^](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnrefyx2wge51myo)**

   My understanding of the hopes of OpenAI and Anthropic is that they want to succeed by spending a lot of compute on automating alignment research. OpenAI's Superalignment announcement states it almost verbatim: build a "roughly human-level automated alignment researcher", scale with compute, iteratively align superintelligence. Anthropic published "Automated Alignment Researchers" work in April 2026.
2. **[^](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnrefbf05angu8q4)**

   Related: [The Hidden Complexity of Wishes](https://www.lesswrong.com/posts/4ARaTpNX62uaL86j6/the-hidden-complexity-of-wishes).
3. **[^](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnrefcm92bbyzqyt)**

   The [List of Lethalities' #13](https://www.lesswrong.com/posts/uMQ3cqWDPHhjtiesc/agi-ruin-a-list-of-lethalities#block28) talks about trying to make problems that you'd expect to appear at the superintelligence level show up earlier, so you can study them. #13 suggests alignment-faking as an example. Anthropic and Redwood actually went and made this happen: they gave hints to a system that it was in training, long before the systems could have figured this out themselves, and then looked at what the systems did. The systems did, in fact, learn to fake alignment.
4. **[^](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnref9cru5c6oaml)**

   We don't really know how human minds work. Designing a superintelligence that does exactly what we'd want it to do seems significantly harder than figuring out human minds, for many reasons, most of which I'm not at all getting into here as it's not a main point of the post.  
     
   Alignment is a pre-paradigmatic field that is not able to get much empirical feedback from reality on its problem. I've expected, and I think it's presently the case for a lot of the research of the kind that needs to succeed, that there's a bottleneck in people who are able to think about this general, large, problem, that's hard for us to talk about precisely, that has lots of moving parts, that involves thinking about all kinds of different things, and be able to think of a possible path in that space. This requires a lot of general intelligence and goal-directedness.  
     
   For example, if we had dozens of research projects with goals and leadership's intelligence similar to infra-bayesianism's, maybe one of them would succeed in those isolated goals and give us a way of talking about learning that would work descriptively (to talk about minds in general / some particular minds) or prescriptively (would allow us to talk about specific kinds of agents that we want to engineer). (The number might be in the hundreds for the goals of infra-bayesian physicalism.) And my impression is that the bottleneck in infra-bayesianism has been a lot more in the time/attention of Vanessa Kosoy, who understands the project and can formulate the things to pursue to advance the project, than in smart mathematicians and researchers, who can dig into specific things. There aren't many people who can presently do what Vanessa Kosoy can do.

   *(See also:* [*AI alignment researchers don't (seem to) stack*](https://www.lesswrong.com/posts/4ujM6KBN4CyABCdJt/ai-alignment-researchers-don-t-seem-to-stack)*.)*
5. **[^](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnref1h18fuesi53)**

   Fortunately, you can often stack humans working for long periods of time into a human researcher community that is effectively somewhat superintelligent yet doesn't optimize for its goals in ways that would lead to the deaths of everyone: humans are normally pretty aligned, at least in the limited sense of not wanting everyone to die, even in very unusual contexts. This is not true for AIs; the Hugging Face and related incidents are evidence of that.

   *See also:* [*Corporations vs superintelligences*](https://www.lesswrong.com/w/corporations-vs-superintelligences)*.*
6. **[^](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnrefthz950n170c)**

   Solving alignment is very hard and requires effectively superintelligent cognition.

   To build Stockfish, people first had to sit in a chair and figure out that chess is a tree, figure out Turing machines, then figure out how you'd solve chess with infinite compute (by enumerating the tree). Without that step, empirical efforts to automate playing chess wouldn't have a chance; one cannot get to Deep Blue, or to Stockfish, without that part of the tech tree. This tech tree produces MCTS and an objective function that works for AlphaGo. We don't have that part of the tech tree for alignment. We don't have an objective function that would work. We don't know how to build, even with infinite compute, a system aligned to human values; we don't even know how to build, with infinite compute, a system that would maximize the amount of diamond in the universe.[[6]](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fn1xkonv8tki9) This is a tiny part of the problem, but if you don't know how to [solve a problem with infinite compute](https://www.lesswrong.com/w/methodology-of-unbounded-analysis), you're not going to solve it in the real world; we've not made even the first step yet.

   I think the constructive part of building a superintelligence safely requires the science that allows understanding all the parts it is made of and interactions between all of the parts and engineering to build those parts to optimize precisely for what we'd want.

   There's also an adversarial, security mindset-shaped part: I suspect that without having done a lot of agent foundations-flavoured research, many of the hard bits of the alignment problem are not solvable, and some can be hard or impossible to even notice.

   *(See also:* [*On how various plans miss the hard bits of the alignment challenge*](https://www.lesswrong.com/posts/3pinFH3jerMzAvmza/on-how-various-plans-miss-the-hard-bits-of-the-alignment)*.)*
7. **[^](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnrefcegqlo9xzzr)**

   E.g., imagine you tried to get around some of the [fundamental issues](https://www.lesswrong.com/posts/vCQNTuowPcnu6xqQN/distinguishing-test-from-training) with trying to make sandboxes that fool a superintelligence by making other AI systems run the sandbox. One thing a superintelligence can do is check whether the world it's interacting with is itself a superintelligent optimizer — because our actual world is one. In particular, we have markets. If a superintelligence tries to make a transaction on real markets in the world it's observing, it should expect a superintelligent amount of optimization in response. It's fairly easy to check, if you're superintelligent, whether there's powerful optimization behind what you're seeing, and you can't fake that. Financial markets are connected to everything else, so you can't build a fake world without realistic markets.  
   With an iterative alignment approach, could you use other AIs to fake the response of the markets and the rest of the real world? Well, you'd need a superintelligent amount of optimization going into it. If you have somewhat dumber models — a lot of them — and as a result get a superintelligent amount of optimization, the question is whether there's actually superintelligent cognitive effort coming out of the system. And general superintelligent optimization out = superintelligent cognition, whatever it's made of. Using a swarm to build a sandbox that fools a superintelligence fails for the identical reason as using it to solve alignment: if the swarm is sufficiently capable for that, it kills you instead. It is not easy to come up with a scheme that would really escape the chicken-and-egg situation.
8. **[^](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnrefa64fn4e968c)**

   A system that finds and completes the research directions that actually matter has to think about how to direct its thoughts and what avenues to pursue and be trying to achieve results; consequentialist cognition is useful for many things, including research; if your system is sufficiently capable to successfully solve generally very hard problems, it doesn't matter how exactly you reached it and how much RL you did; it is still goal-oriented.
9. **[^](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnrefew52u2j3u8e)**

   Note also that if you send a huge number of theorem statements there, the safety property is not compositionally preserved.
10. **[^](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnrefqt5v25ctwta)**

    Mech interp, if you solve it, gives you part of the tech tree: studying current, non-superintelligent models could reveal a lot about how intelligence works and give us the foundational understanding of many parts of it.

    A sad fact is that mech interp has made approximately no progress on any of its real problems so far: we have still not reverse-engineered any algorithm a general AI implements that would solve a problem we didn't already know how to solve with a program in Python. Can mechanistic interpretability be intractable?

    Much of physics is very messy. But physics has to compute relevant observable phenomena somehow (physics fundamentally runs only computable processes, though some of them might not be very reducible); if something is a convergent result of a seemingly chaotic underlying process, there have to effectively exist shortcuts. Even if the chaotic process is hard to model or engineer against faithfully, to the extent the higher-level phenomena have some structure in them, the way the physics produces that structure can be figured out. Some people thought protein folding was an impossible problem to solve, even for a superintelligence; we've solved it. Some people thought artificial flight is an impossible problem to solve; we used wind tunnels and engineered airplanes without much ability to model why the wings work. Physics is, in fact, able to find lower-energy states fairly efficiently; even though for some proteins, there's a way to go even lower (that causes prion disease), to the extent it's not very tractable for physics to stumble across such things, it does not; whatever physics can find, nothing stops us from finding.

    The alien artificial minds that talk to us are incredibly messy. Yet, we have full access to what they're built of — all of the numbers. And unlike neurobiology, we can intervene on the activations and see what happens. Even if their internals are poorly represented by the numbers that we see, it's not a problem fundamentally more difficult than physics; it's just larger.

    Mechanistic interpretability stands out from the rest of AI safety in its scalability. Any empirical result can be verified: if you've reverse-engineered something a neural network is doing, others can check it. This kind of feedback from the real world is unusual for other ways of gaining foundational understanding of intelligence and agency, and so mech interp is likely to be a much faster way to unlock some parts of the AI safety tech tree.

    (There are capability externalities to be aware of, as with a lot of AI safety-related research. I'd be excited about mech interp efforts outside of the frontier labs, done without spreading the results outside of a selected community of people who pledge not to work on AI capabilities.)
11. **[^](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#fnref1xkonv8tki9)**

    There are [many problems](https://www.lesswrong.com/w/diamond-maximizer) that one can notice by thinking about it or point at using a diamond maximizer. For example, imagine you built an AI that tried to maximize diamonds, but you didn't know about quantum mechanics. Say you specified "diamond" as a particular arrangement of atoms. The AI looks for carbon atoms in that arrangement, does some experiments, and discovers quantum mechanics — and that atoms, as you defined them, don't exist. If you define ontologically basic atoms, and the AI concludes that thing doesn't exist in this universe, what does it do? Plausibly, it starts only caring about worlds that do have ontologically basic atoms — worlds that work on atoms and contain our world, with quantum mechanics, but simulated. Because you were confused about how physics actually works, your AI now spends its compute trying to influence some outer simulation, kills everyone here, and produces zero diamonds in our universe — even though you were able to point it at some definition of diamonds. You'd have been fine with everyone dying as long as you got diamonds, but you don't even get that, because in the world the AI actually cares about, there's no diamond at all. This is [the ontology identification problem](https://www.lesswrong.com/w/ontology-identification-problem). It's very hard to point at things in the real world in a way that directs optimization toward them, for many reasons including this one. The AI can even understand that you meant the diamond in the real world, but it wouldn't care; pointing optimization at the things you actually care about is much harder — and we don't know how to do that. And even setting aside quantum mechanics, we still don't know how to specify "diamond" and build something that optimizes for it. We certainly don't know how to set up a neural network that, given infinite compute, gets you maximum diamond.

    Human values [are not particularly less complex](https://www.lesswrong.com/w/complexity-of-value) than the utility function for maximizing diamond (although possibly not particularly harder to point at, once you can point at things as optimization targets well).

  
  
[Discuss](https://www.lesswrong.com/posts/b6GpdJb6QLZTQGhpr/using-ai-to-solve-most-of-alignment-is-a-fundamentally#comments)
