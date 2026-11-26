---
title: "What makes a problem difficult for humans? What makes a problem difficult for AI?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 65
published: "2026-11-27T02:10:59+08:00"
link: "https://www.lesswrong.com/posts/y2Z9HPgYPuAgTxvD9/what-makes-a-problem-difficult-for-humans-what-makes-a"
tags: ["黎曼猜想", "AI能力评估"]
---

# What makes a problem difficult for humans? What makes a problem difficult for AI?

LessWrong文章借AI数学进展讨论人类与AI所遇问题的难度差异并重估AI能力。

[阅读原文](https://www.lesswrong.com/posts/y2Z9HPgYPuAgTxvD9/what-makes-a-problem-difficult-for-humans-what-makes-a)

## 内容

> *“… one thing we've learned in the past few years is that people's ability to come up with those sorts of rationalizations is infinite. It is staggering, right? And so, yeah, so I think, you know, I was, you know, maybe with some exasperation, you know, sort of answering another such person and just saying, look, even if it were only, you know, a beginning grad student, but it knew the entire literature of math, you know, like this without having to look anything up.*
>
> *And, you know, it could work without stopping and, you know, it could be run in parallel on thousands of problems.*
>
> *And for each problem, it could try thousands of counter-examples and thousands of proof strategies.*
>
> *And, you know, it's not going to be discouraged by the fact that all the experts think that this conjecture is true.*
>
> *You know, if it's, you know, given the task of looking for a counter-example, it'll just do that, you know, with total diligence. never needing to sleep, never needing to eat.*
>
> *You know, I mean, that is, you know, that is something that is amazing, right? And, you know, we would, you know, if we saw anything even remotely like it in a human, then there would be no argument about how amazing it was.”*
>
> - Scott Aaronson interviewed on Curt Jaimungal’s Theories of Everything, [“The Most Significant Moment in Math History Just Happened”](https://youtu.be/3yXtXTwz4J4?si=qTZOXmUdDgJwfDcv&t=2216) [posted 26 October 2026, 20 days **after** OpenAI dumped its mathematical solutions corpus to GitHub, and 26 days **before** the Lean and Mathlib communities publicly certified the Alpöge and Claude’s proof of the Riemann Hypothesis]

## The tl;dr

The Riemann Hypothesis (henceforth RH) breakthrough should prompt us to reconsider two estimates:

1. Our estimates of AI capabilities
2. Our estimate of the difficulty of outstanding unsolved problems

I am not a mathematician, not qualified to judge the mathematical ingenuity of the recently announced and verified RH proof. If you put me on the spot, I would struggle to summarize the Hypothesis itself (“something to do with the number of primes between any span of integers?”). So I am not going to go deep into 1 - plenty of other people around the Internet are doing that already.

But I was trained in philosophy and conceptual analysis, so I feel qualified to weigh in on 2: in what ways can a problem be difficult? And is that estimate of difficulty indexed to human minds?

**A problem can be historically difficult because pursuing its solution demands a historically improbable researcher.**

Someone with the right combination of knowledge, temperament, patience, intellectual independence, institutional freedom and available time. A Newton, an Einstein, a Darwin, a Pauling, a Shannon

Perhaps some of our outstanding problems have been waiting not for a greater intelligence, but for the right investigators to become less improbable.

TL;DR - I think frontier AI is making the right investigators more probable.

## What do we mean by ‘difficult’?

Many people are updating their estimates of AI intelligence, and timelines to milestones like recursive self improvement (RSI) and artificial superintelligence (ASI). The reasoning goes a bit like this: we thought RH was extraordinarily difficult, and therefore something capable of solving it must be extraordinarily intelligent. Anthropic’s unreleased AI solved it, therefore Anthropic’s unreleased AI must be extraordinarily intelligent.

That reasoning leaves out something: how we estimate and understand difficulty itself. For virtually the entire history of intellectual inquiry, human intelligence has been the instrument of investigation and the instrument by which we have measured the difficulty of investigation. Compare “this stone is heavy” relative to an average man, a bodybuilder, and a forklift.

Though we have dreamed and imagined what they might do, we have never before had access to a general-purpose intellectual instrument with a substantially different distribution of strengths and weaknesses than human beings.

Though perhaps Moravec’s Paradox should have been taken more seriously: the way a mind comes to be will shape what it finds easy and what it finds hard. It used to be nearly impossible to get robots to walk more than a few steps or distinguish photographs of cats from photographs of dogs, whereas human infants master both in their first years of life. Chess, on the other hand, was thought to be one of the pinnacles of human intellectual endeavor, but computers overtook the very best human players in 1997, and at Go (the other game-related pinnacle) in 2016.

Before we revise our estimates of just how intelligent machines have become, it would be worth examining what we meant when we declared problems to be difficult.

## Difficulty is a general predicate, not an ambiguous or vague one

When we say that learning Mandarin, factoring enormous integers, lifting a refrigerator, and reconciling general relativity with quantum field theory are difficult, we aren’t using four unrelated meanings. Each case is describing resistance an agent encounters in achieving some goal.

Difficulty, however, is multidimensional: the sources of the difficulty differ from domain to domain. And further, ‘difficult’ is indexed to the agent dealing with the problem, and the capacities and resources the agent can use to solve it.

As I noted above, something can be genuinely difficult for a human being, without its difficulty being intrinsic and agent-independent.

I’m not saying that the difficulty is subjective, where we just need to say “I think I can, I think I can, I think I can…” more. And there are genuine physical, logical, and computational limits. But we need to be careful in parsing exactly what dimensions any given problem is difficult on. And sometimes the problem is difficult because we haven’t parsed what type of difficulty is actually in play.

## Roman Mountains

Aside from some minor geological uplift and erosion, the mountains contemporary civil engineers face are fundamentally the same physical masses that Roman engineers had to contend with: large, heavy, difficult to move, and in the way of our destinations.

A particular path from A to B would be judged, by a Roman engineer, as prohibitively expensive. Too steep for horses, no water springs for a rest stop, inaccessibly cold and snow-covered for much of the year.

With twenty centuries of advances in metallurgy, chemistry, machinery, and energy storage, we can think about more A to B routes than the Roman engineers could. Including many they never would have considered, like just blasting tunnels straight through the mountains. Physical geology didn’t change, we’re biologically still quite similar to those Roman engineers, but we have blasting gels and tunnel boring machines and more resources to spend on choosing a road relative to its economic and practical value.

But the Roman engineers were not wrong about how difficult the path was… relative to Roman conditions.

What if, I am asking, a major part of our inventory of outstanding intellectual problems is a map of the territory drawn by Roman engineers?

## Five axes of difficulty

The axes below are not mutually exclusive or totally orthogonal to one another. Most interesting problems are on several. But distinguishing them lets us ask which particular obstacles AI is overcoming. Or, what qualities of AI minds make problem P tractable rather than intractable.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/y2Z9HPgYPuAgTxvD9/jcivtkxyawbasju4sgnx)

To most of these, we can match up concrete AI achievements:

#### **Combinatorial difficulty: AlphaEvolve and the kissing number problem**

* Problem: Given a sphere, how many other spheres of equal size can simultaneously touch it without overlapping?
* This is a longstanding mathematical problem that becomes increasingly challenging in higher dimensions. Google’s AlphaEvolve discovered a [configuration of 593 surrounding spheres in eleven dimensions](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/?utm_source=chatgpt.com), establishing a new lower bound. The system used an evolutionary search process guided by a language model.  
  It did not need to reinvent geometry. It needed to find a configuration that human mathematicians had not yet found.

#### **Integrative difficulty: Google’s AI Co-Scientist**

* Problem: Modern biomedical knowledge is distributed across an enormous body of specialist literature. A researcher may possess all the knowledge necessary to understand a discovery once it has been made, without having encountered all the findings necessary to make it.
* Google’s Co-Scientist [independently arrived at a then-unpublished discovery about bacterial gene transfer relevant to antimicrobial resistance](https://doi.org/10.1038/s41586-026-10644-y?utm_source=chatgpt.com). The same research programme generated drug-repurposing hypotheses for acute myeloid leukaemia and identified potential therapeutic targets for liver fibrosis, followed by laboratory validation.
* This suggests that some undiscovered scientific knowledge may effectively be latent in our existing body of published knowledge.

#### **Cognitive difficulty: Alpöge, Claude and Lean**

* Problem: Riemann Hypothesis, how to prove it. Dr. Karoly Zsolnai-Feher [gives a breakdown](https://youtu.be/hwWlEuI359w?si=cug3LuHlng_dCuLl).
* Alpöge released the [formal proof](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/?utm_source=chatgpt.com) as a library comprising approximately 17 million lines of Lean code. Human mathematicians have traditionally needed to organize mathematical arguments into structures that human minds can reliably follow and communicate. And the human minds that need to follow it include the mathematician doing the research.
* That constraint, of maintaining intelligibility and compressing for clarity, doesn’t apply to AI working in conjunction with formal verification machinery. Or it doesn’t apply in the same way. It becomes possible to construct and establish the correctness of arguments before achieving a satisfactory human-readable account of them. Establishing that something is true and achieving an intellectual understanding of why it is true may now be separable parts of mathematical research.

#### **Computational difficulty: GraphCast**

* Problem: Numerical weather forecasting traditionally requires enormous computational resources to model the evolution of atmospheric conditions. Supercomputers, in other words, running for hours or days.
* Google’s GraphCast [demonstrated the ability to produce a ten-day global weather forecast in under a minute](https://deepmind.google/blog/graphcast-ai-model-for-faster-and-more-accurate-global-weather-forecasting/?utm_source=chatgpt.com), outperforming a leading conventional forecasting system on most of the evaluated measures. It achieves this by learning to predict atmospheric evolution rather than performing the same calculations as conventional forecasting systems. Although training the model has its own computational cost, the cost of producing subsequent forecasts is radically reduced.

#### Conceptual Difficulty: ???

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/y2Z9HPgYPuAgTxvD9/syjf4yxyzpu1biiths99)

Here, I don’t have an unambiguous example. I can cite you plenty of problems that are (as of this writing) unsolved, but I cannot cite any AI-driven discoveries that involved a conceptual breakthrough.

Conceptual difficulties seem to be on a different plane than the four difficulty axes I have explored so far. And this is because if you need a conceptual breakthrough to solve a problem, you’re not going to find a solution in the other four axes no matter how good you get at them. You have to change how you look at the problems.

I think a comparison can make this clear: an AI trained in material science investigating the properties of a million possible polymers with simulation tools, automated experimental procedures, and vast compute for analyzing data. I would expect this AI, if sufficiently strong in the above four axes, to make substantial progress. Maybe discover materials that can transform entire industries - strong plastic that is stiff forever but biodegrades immediately with the application of a harmless enzyme, super greases for electric motor gearboxes that halve energy transfer losses due to friction, a material capable of withstanding neutron embrittlement to make Tokamak fusion reactors commercially viable.

But then imagine one of our most extraordinary modern, sample efficient AIs, one that the leading labs keep for internal use. Have it train an AI using only human physics, mathematics, and other knowledge up to 1904, embedding its own sample efficient learning. In other words, make it superhuman at the four axes above. Then ask it to solve **one** of the following outstanding problems:

1. Why does the energy of electrons emitted by illuminated materials depend on the frequency rather than the intensity of light?
2. How can Maxwell's electromagnetism be reconciled with the mechanics of moving bodies?
3. What happens to the mass of a body when it emits energy?[1](https://mflood.substack.com/p/what-makes-a-problem-difficult-for#footnote-1)

These problems are not solvable by doing more calculations, investigating more permutations, consulting more literature, or just thinking longer and harder. Einstein solved them by re-conceiving what light, space, time, and energy fundamentally are. No amount of search within a representation is equivalent to searching among possible representations.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/y2Z9HPgYPuAgTxvD9/dzhhabn0aakre3gfzdmt)

The other benefit of a conceptual breakthrough, possibly the main one, is that once you have it further discoveries become achievable with that new framework. And you can ask extraordinary new questions:

1. How much energy must two colliding particles possess to produce a previously unknown massive particle?
2. Under what circumstances will two people disagree about the time ordering of events at great spatial distances from one another?
3. How fast does a spacecraft need to go for its passengers to experience only ten years while a hundred years elapsed on Earth?

Conceptual breakthroughs are, in many ways, the province of philosophy. The history of philosophy is full of problems that puzzle the best thinkers, sometimes for millennia, till someone found a way of conceptualizing the problem that made it tractable. That is, that changed on what axes the problem was difficult. Perhaps, for some problems, the difficulty mass or area is preserved, but its distribution changes after a conceptual breakthrough: maybe now the problem requires a thousand human years of computation, but we have inexpensive computers that can do a thousand years of human computations in a few minutes.

Sometimes we need to recognize that the distinctions we were drawing were contingent rather than necessary. Sometimes they require noticing that apparently unrelated phenomena are instances of the same underlying structure. Sometimes they demand abandoning questions that generations of thinkers mistakenly thought were well-formed.

One thing conceptual breakthroughs make clear is that it can matter enormously what kind of mind is doing the investigating. What Poincare found salient is not what Einstein found salient, though both were human beings living in the same period with extensive mathematical training. And just because you can search a space of solutions thoroughly doesn’t mean you are looking in the right place.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/y2Z9HPgYPuAgTxvD9/bs6vakoxlrysuaznyite)

## Mistaken estimates of difficulty

Let’s imagine a species that has extraordinary working memory, far greater than the handful of discrete chunks of information humans can ordinarily hold in working memory. But this hypothetical species has very limited spatial intuition: they rely on something akin to touch and taste to navigate more than sight. Their mathematical development might proceed in a radically different order than ours. They would find different obstacles, develop different disciplines, and cultivate different conceptual tools to help them bridge their spatial handicap but take advantage of their working memory excess.

And we’d meet them someday, in some distant future, and exchange math proofs. We’d show them our Riemann Hypothesis proof, and they’d nod along and say “solved that early on” and show us an elegant proof that fits on a few pages. Then we’d show them an elementary visual proof of the Pythagorean theorem and they’d say “holy shit, we had to develop AI to prove that!”

We’d both be right about how hard our problems were. Our mistake would be assuming they’d be just as hard for anyone else.

Ethan Mollick and his colleagues describe a “jagged technological frontier” for AI capabilities. In that light, a few of our rules of thumb for judging difficulty need another look.

* How long a problem has gone unsolved is evidence of its resistance to historical methods of investigating it, not its intrinsic difficulty
* The number of brilliant human minds that have failed to solve it is evidence of the problem’s resistance to human intelligence, not to intelligence itself
* Neither of the above establishes how resistant the problem is to a different intelligence
* (Moravec’s Paradox again) some things that human beings accomplish effortlessly may prove extraordinarily difficult for machines.

Which questions have we stopped asking, given up on, or filed away “for later” because we mistook their historical intractability as their intrinsic difficulty?

## AI Research and Recursive Self-Improvement

On November 13, Dwarkesh Patel published [The avalanche that hit math is coming for AI development](https://www.dwarkesh.com/p/rsi?utm_source=chatgpt.com). On November 24 he published a follow up, [responding to objections](https://www.dwarkesh.com/p/rsi?utm_source=chatgpt.com) to his argument and forecast. I don’t want to go into deep detail on his argument, or the counter arguments, or do a Robin Hanson type analysis of what people arguing about this are actually doing.

Briefly, Patel argues that AI research has many of the same characteristics that made mathematics and programming so tractable to AI. This means that we should have a higher expectation that AI will make rapid progress at AI research, and that this could compress decades of capability development into a very short period, perhaps as little as 3-4 years.

Using what we have been talking about above, I think the best approach to the debate is to ask just what it is that makes AI research difficult: what kind of difficulty is finding learning algorithms, improving compute and sample efficiency, and enabling continual learning without catastrophic forgetting?

For me, the question comes down to sample efficiency: human beings acquire remarkably generalizable knowledge compared with contemporary model training runs. How much of the difference is going to be overcome by optimizing existing techniques, and how much requires a fundamentally different conception of machine learning? And, on the latter, are machines capable of conceptual breakthroughs?

Conceptual breakthroughs are not, in AI research, totally orthogonal to the other axes: the transformer breakthrough emerged from existing, measurable research objectives. Kind of like Archimedes in his bath.

Because if the central difficulties are conceptual, we might have a substantial amount of breathing room before a paradigmatic breakthrough that exponentially accelerates AI capabilities. If the difficulties are combinatorial or integrative, the situation could be radically different. And if the difficulties are combinatorial or integrative, then like the Riemann Hypothesis, we already possessed the conceptual machinery to find the answers, but not the intellectual machinery to exploit those concepts fully.

I would caution that just because the difficulties may be (a) conceptual and (b) conceptual breakthroughs are intractable to current AI systems, doesn’t mean we are necessarily safe. Dangerous capabilities in AI systems don’t need to wait on superintelligence. And superhuman combinatorial, cognitive, integrative, and computational abilities in contemporary AI may enable human researchers to make the conceptual breakthroughs far sooner than they otherwise might have. Consider what primitive early computers did for Los Alamos’ progress towards the Super or hydrogen bomb.

But verifiability is not tractability. We can know what improved sample efficiency looks like, we can know how to measure it, but we do not necessarily know whether attaining it requires exploring more permutations of existing algorithms. Or whether it requires reconceptualizing learning itself.

## All roads Lead to Rome (and some are straighter than others)

Back to our Roman engineers. They would be entirely justified in concluding that the shortest route through the Alps was infeasible: it was too steep, it required ascending too far, it would take too many slaves to haul away the rubble and smooth the paths. What the engineers could not have known was which source of difficulty would cease to matter, and when.

I think our assessment of the obstacles between contemporary AI and vastly more capable, even superintelligent, AI is similarly conditioned. Maybe the lesson of the Riemann Hypothesis is less about how intelligent AIs have become than how poorly calibrated our maps of intellectual difficulty are.

  
  
[Discuss](https://www.lesswrong.com/posts/y2Z9HPgYPuAgTxvD9/what-makes-a-problem-difficult-for-humans-what-makes-a#comments)
