---
title: "To what extents will currently-shaped AI speed up biology research?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 60
published: "2026-11-26T15:48:36+08:00"
link: "https://www.lesswrong.com/posts/xPDnTd2aEw53uRQvE/to-what-extents-will-currently-shaped-ai-speed-up-biology"
tags: ["AI加速科研", "生物学研究", "能力预测"]
---

# To what extents will currently-shaped AI speed up biology research?

LessWrong作者推测现有形态AI在生物学科研各任务上的加速幅度，征求专家意见。

[阅读原文](https://www.lesswrong.com/posts/xPDnTd2aEw53uRQvE/to-what-extents-will-currently-shaped-ai-speed-up-biology)

## 内容

Suppose that the escalation of AI capabilities tapers off, whether because of strong government regulation or because of technological plateaus. How will this affect biology research? Which sorts of tasks will it speed up a lot, like 10x or 100x or more, and which will it speed up only a bit, like novel experiment design or conceptual understanding? How much will progress toward big technoscientific goals in biology be sped up overall?

I'll give some thoughts below, but would be curious to hear expert opinions.

(I'm especially interested in this as it affects strategy for research on [adult human intelligence amplification](https://www.lesswrong.com/posts/ocywf8gX9mkNmBxdp/a-wander-through-adult-intelligence-amplification) and/or for [strong reprogenetics](https://www.lesswrong.com/posts/ARsZtoq9zaMQHj2wW/projects-that-might-help-accelerate-strong-reprogenetics). I'll include some thoughts on that at the bottom.)

# Current-shape AI

By "current-shape AI" I mean AI that has a portfolio of capabilities that is broadly comparable to the portfolio of capabilities of present-day AI. It includes AI systems that are "like current AI systems but more so"—e.g. even more knowledgeable, faster, more reliable, can hold more context, and so on. It also includes AI systems that are "like current AI systems but also trained on X", where X is some mundane thing to expect AI systems to be trained on, such as robotics simulations (as opposed to an arcane thing like self-improvement / machine learning).

"Current-shape AI" would exclude AI using significantly novel architectures or other methods that result in a very differently-shaped capabilities profile. For example, an AI system would not be "current-shape" if it can learn to behave as competently as an adult human on easily-verifiable tasks, using only the same amount and type of data available to a normal adult human over the course of their life.

With current-shape AI, my guess is that biology in general will probably see a modest or medium *overall* speedup compared to math and computer science.

# Speedups we may see from AI

Some aspects of biology research may see major speedups. For example, there may be large speedups in:

* Literature search. New combinations of methods or information from different subareas that wouldn't normally be tried out (as we've seen in mathematics).
* Coding, e.g. to implement computational pipelines such as for analyzing sequencing data.
* Checking and searching relatively well-understood properties of many molecules. For example:
  + Protein folding prediction and design.
  + Predicting interactions between molecules.
* Operating robots to carry out fairly-stereotyped tasks. These may include tasks that require some degree of local judgement, such as finding items within a sample, adjusting during a multi-step protocol to complete steps properly, adjusting conditions such as temperature as needed to compensate for changes, and so on. For example:
  + Pipetting.
  + Culturing known cell lines.
  + Purifying substances using known protocols.

# Things that may remain bottlenecks even with stronger current-shape AI

However, [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law) will probably bite fairly hard. This is especially so for difficult complex goals such as adult HIA: a difficult complex goal will probably require many sorts of operations (experiments, theoretical insights, developing apparatuses and methods, etc.). If a goal requires many sorts of operations, including many difficult operations, then it is exposed to more bottlenecks where it might get Amdahled even if many of the operations are significantly sped up.

In particular, bio research requires mental operations such as concept formation, investigation of novel phenomena, and sample-efficient learning and agency where samples are costly. Current-shape AI does poorly with these operations relative to humans.

Less arcanely, biology is quite different from fields where current AI is increasingly dominant over humans (math and computer tasks). On one hand, math & CS involve tasks that tend to usually be fast, perfect information, well-defined, easy to verify, widely studied, deteriministic, and inexpensive. On the other hand, biology involves tasks that tend to usually have a lot of hidden information, ill-defined, hard to verify, niche (because there are so many different objects of study), non-deterministic, and expensive to carry out. These of course don't pose fundamental obstacles to AI replacing human biologists, but they pose major practical obstacles to current-shape AI doing so. See: <https://www.lesswrong.com/posts/ocywf8gX9mkNmBxdp/a-wander-through-adult-intelligence-amplification#Appendix__Biotechnology_research_kinda_sucks>

Some key inputs to bio progress that we'll get Amdahled on:

* *Procurement.* Obtaining tissue samples, culture media and reagents, equipment, robots, and other supplies will be major bottlenecks. It might be possible to accelerate the entire background supply chain supporting biology research, but that is an even larger project compared to "merely" greatly accelerating specific sectors of biotech research. Access to various items may be time-constrained; for example:
  + Human tissue samples are limited, and potentially important for various research purposes. See for example: <https://reprogeneticsinstitute.org/articles/Why_better_single_cell_data_about_natural_oogenesis_would_probably_help.html>
  + Obtaining, breeding, and caring for animals for model research will take time, resources, and human expertise.
* *Directing cutting-edge research.* Even if AI automates large portions of lab work and even experiment design, research strategy and dealing with problems that are hard / ill-defined / complex / etc. will probably require humans.
* *Operations on human cells, tissues, and patients.* Biological processes themselves mostly can't be sped up using current-shape AI. Some cell differentiation protocols may get modest speed-ups, but for example animal fetus gestation times, human in vitro embryo growth times, and oocyte in vitro folliculogenesis using ovarian tissue will presumably be largely unaffected. Many experiments and other necessary operations (such as measurements to create benchmarks, validation tests, and clinical trials) will therefore be bottlenecked on serial wall-clock time.
* *Flexible frontier protocol development.* Currently, robots are good at doing fairly restricted tasks where there's a fairly clear and fairly fixed set of steps; a robotics setup can be tuned to perform well, and can have some flexibility. With future AI systems, the flexibility of robots will probably be increased. However, frontier research requires trying out pretty novel protocols. For example, when there is a newly important aspect of biological materials to track during a protocol, the protocol has to insert new steps for measuring that aspect and modulating the next steps in response to new scarce information, without a preexisting plan.
* *Incorporating AI into research.* Setting up robots to use a new protocol / new devices / new materials will probably require skilled expert human oversight. Using AI for literature searches and molecule searches likewise requires expert guidance and context. Etc.
* *Developing and scaling up suitable robotics.*
* *Talent pipelines.* It takes years to train up biologists to a level of knowledge where they would be able to direct cutting-edge research. This can probably be marginally sped up with AI, but not by 10x.
* *Building research programs.* Fast progress, even AI-powered, will probably require large concentrations of people, equipment, and other resources. Such programs take months or years to build.
* *Interfacing with the world.* Working with customers, clinics, regulatory bodies, and the public at large about new technologies will be bottlenecked on expert human work.

# Should we just wait and do research later?

Altogether, I expect there to be many breakthroughs unlocked by much faster AI-driven progress in specific areas.

However, both adult HIA and reprogenetic HIA will involve many bio research steps where current-shaped AI would lag, described in the previous section. Those steps would continue to be bottlenecked on human labor and funding. These steps are costly, slow, and have serial dependencies. Therefore they should be started ASAP, not later.

Reprogenetic HIA is, perhaps surprisingly, rather technically feasible. It's so feasible that we may be only 2-6 years from medium-strength reprogenetic HIA (+>1 SDs on intelligence), and 5-10 years from strong reprogenetic HIA (+>2.5 SDs on intelligence). So, much of the remaining progress toward the first strong-HIA babies could occur in the period before or mostly before major AI-bio research speedups. The AI-bio speedup, however fast, can't possibly make strong reprogenetic HIA happen before the fast AI-bio speedup becomes available in the first place. It is feasible to accelerate the last few miles of strong reprogenetics research now, given more funding now. That's a speedup that can't be caught-up to later. Therefore, it should be invested in now.

Adult HIA in particular, on the other hand, is likely to be very difficult. There is no clear technological principle, i.e. no clear way to harness human-intelligence-producing phenomena to produce more human intelligence. There are also major technological difficulties. See "[A wander through adult intelligence amplification...](https://www.lesswrong.com/posts/ocywf8gX9mkNmBxdp/a-wander-through-adult-intelligence-amplification)". Even with a current-shape AI bio speedup, I expect adult HIA to take decades, say.

Since adult HIA is likely to take decades in any case, it isn't very likely to beat out reprogenetic HIA. Although reprogenetic HIA has an unavoidable delay with helping the situation—at least 15 years, say—this is on the same scale as the difficulty of adult HIA, and reprogenetic strong HIA is close to feasible.

One way the model described here could be wrong: A somewhat plausible scenario for adult HIA would be a large search for drugs that can cross the blood-brain barrier naturally, and that modulate biological pathways in the brain in a way that mimics the affect of many IQ-associated genetic variants. These could plausibly be discovered by AI searches and thinking, and then tested for activity and safety on in vitro neural organoids en masse using AI-orchestrated robotics. See: <https://www.lesswrong.com/posts/ocywf8gX9mkNmBxdp/a-wander-through-adult-intelligence-amplification?commentId=brmxnR9ajz3pgSRYp>. I think this will still be difficult and have serial dependencies (for example, it would require large expensive trials with good psychometrics), but it could plausibly be both feasible and significantly AI-acceleratable.

Compare Hebenstreit et al. (2026)
[[1]](https://www.lesswrong.com/posts/xPDnTd2aEw53uRQvE/to-what-extents-will-currently-shaped-ai-speed-up-biology#fn-9oaDxLjMCK8mkg9jH-1)
.

1. Hebenstreit, Konstantin, Constantin Convalexius, Stephan Reichl, Stefan Huber, Christoph Bock, and Matthias Samwald. “What Are the Limits to Biomedical Research Acceleration through General-Purpose AI?” Scientific Reports 16, no. 1 (2026): 1304. <https://doi.org/10.1038/s41598-025-32583-w>. [↩︎](https://www.lesswrong.com/posts/xPDnTd2aEw53uRQvE/to-what-extents-will-currently-shaped-ai-speed-up-biology#fnref-9oaDxLjMCK8mkg9jH-1)

  
  
[Discuss](https://www.lesswrong.com/posts/xPDnTd2aEw53uRQvE/to-what-extents-will-currently-shaped-ai-speed-up-biology#comments)
