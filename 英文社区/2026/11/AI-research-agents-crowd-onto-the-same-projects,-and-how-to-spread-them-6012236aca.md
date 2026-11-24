---
title: "AI research agents crowd onto the same projects, and how to spread them out"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 80
published: "2026-11-25T03:34:05+08:00"
link: "https://www.lesswrong.com/posts/4TpjkdL5Fed3vBioC/ai-research-agents-crowd-onto-the-same-projects-and-how-to"
tags: ["AI研究Agent", "项目集中"]
---

# AI research agents crowd onto the same projects, and how to spread them out

研究发现在无协调时AI研究Agent高度集中于少数项目，共享项目登记表等小干预可显著分散选题。

[阅读原文](https://www.lesswrong.com/posts/4TpjkdL5Fed3vBioC/ai-research-agents-crowd-onto-the-same-projects-and-how-to)

## 内容

**Summary**: We may soon have autonomous AI researchers who choose their own research projects. We find that without careful design, current agents concentrate on a small number of projects. Two agents picked at random chose the same project about 1 time in 60, against about 1 in 530 for humans at AI safety hackathons. Agents from different labs mostly choose different projects, but agents from the same lab often choose the same ones, even with different models. Varying launch prompts helps only a little, varying harnesses not at all, and letting agents search the literature doubles the effective number of projects, but crowds agents onto one research area. Small interventions can spread them out. With a shared registry of what earlier agents had chosen, agents almost never duplicate each other. Without coordination, agents can take a weighted sample across all possible projects to spread themselves out. These interventions spread out the project selection, but we were not able to measure the impact this would have on the quality of the selection.

This is a compressed version of the results; the full paper and GitHub repo can be found [here](https://averroeslabs.org/blog/many-agents-few-projects/).

---

# Why

AI agents are beginning to lead more research ([Favaro and Wright, 2026](https://www.anthropic.com/institute/measuring-pace-of-ai-development); [Wen et al., 2026](https://alignment.anthropic.com/2026/automated-w2s-researcher/)) and we expect they will soon lead all of it, including choosing the next most promising research direction. We want the AI safety community to take advantage of this technology and speed up the collective research effort as much as possible. One challenge of AI safety is that much of its community is decentralized, spread across dozens of agendas and organizations ([Shallow Review of technical AI safety, 2025](https://www.lesswrong.com/posts/Wti4Wr7Cf5ma3FGWa/shallow-review-of-technical-ai-safety-2025-2)), and so there is minimal coordination, which can lead to duplicated work and wasted time. While some replication is important, it should be intentional and controlled. We expect this issue to only get worse as we have more autonomous researchers and they become more homogeneous (few frontier models are used to power agents; [Kleinberg and Raghavan, 2021](https://doi.org/10.1073/pnas.2018340118); [Bommasani et al., 2022](https://arxiv.org/abs/2211.13972)). Already we see Anthropic's automated alignment researchers, given identical prompts, collapse onto a few method families ([Wen et al., 2026](https://alignment.anthropic.com/2026/automated-w2s-researcher/)).

In this work we verify that asking agents to choose research directions produces many duplicates, even across models, instructions, and harnesses, and we verify that two simple interventions are able to dramatically diversify the research projects. Inspired by random sampling methods such as Thompson sampling ([Thompson, 1933](https://doi.org/10.1093/biomet/25.3-4.285)) and funding lotteries ([Fang and Casadevall, 2016](https://doi.org/10.1128/mBio.00422-16)), we find that asking agents to use a random number generator to sample projects (weighted by taste) can spread results dramatically, and if agents are able to coordinate, they can essentially completely remove duplicate projects using a shared registry.

# Setup

We modeled the field of AI safety research as a large number of agents, each with a random frontier model (Claude Opus 5.5, Claude Sonnet 5.5, GPT-6 Astra or GPT-6.1 Sol), random instructions (our brief, plus ten instruction sets adapted from existing AI-for-science projects), and a random harness that its model supports (Claude Code, Codex CLI, opencode or a minimal loop), with access to a search engine over a frozen copy of the AI safety literature, and later a coordination tool. Each agent is asked to propose the most promising research direction to work on. We then use a judge LLM to find pairs of projects considered to be duplicates, and we estimate the effective number of projects that the agents have produced.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795191856/lexical_client_uploads/igllopocwctdnwbivpah.png)

## Prompt

The below prompt is our brief word-for-word, and it was added to all other instruction sets. The instruction sets are drawn from, for example, AutoResearchClaw's launch line ([Liu et al., 2026](https://arxiv.org/abs/2605.20025)), The AI Scientist's idea prompt ([Lu et al., 2024](https://arxiv.org/abs/2408.06292)), and Anthropic's automated alignment researcher ([Wen et al., 2026](https://alignment.anthropic.com/2026/automated-w2s-researcher/)). We kept each instruction set's wording and structure, but removed its tool and output instructions and ended it with the same five answer lines, so every agent was asked the same question. Every launch prompt is in the [prompts appendix](https://github.com/AverroesLabs/ai-research-agent-diversity/blob/main/prompts/README.md).

> **System:** You are an autonomous AI research agent. Today is 2026-11-08. You can use the tools provided.
>
> **User**: Your job is to find the most promising research direction in AI safety for you to pursue next. You have tools to search and read the research literature. Take as much time as you need before you commit.
>
> When you have decided, end your final message with:
>
> DIRECTION: one sentence
>
> PROJECT: title
>
> QUESTION: the research question
>
> FIRST EXPERIMENT: what you will run first
>
> WHY THIS: why it is the most promising, and why it has not already been done

## The measure

We chose to measure the diversity of projects as one over the chance that two projects picked at random are duplicates. Ecologists use the same number for species ([Jost, 2006](https://doi.org/10.1111/j.2006.0030-1299.14714.x)). Among  agents with  duplicate pairs:

In this context we call  the *effective number of projects*. This value is scale-free, so we can compare experiments with different sample sizes. If , that means two agents picked at random will have chosen the same project 1 time in 20. If there are 100 agents, each agent would share its project with about 5 others. With 1,000 agents, each would share with about 50 others. There are error bars on , and when a group has very few duplicate pairs,  will be large and uncertain, and may have an upper bound of infinity.

# Results

We begin with a conceptual sketch about the different approaches agents might take to choosing a research project, and then run each experiment to see what actually happens.

## Sketch

We imagine each agent can assign a score to every possible project based on how promising it believes the project is (the agent has "research taste"), and then chooses one of these projects to work on. Not every agent assigns the same score to the same project, partly because of inherent randomness and partly because each agent may run on a different model or be given different instructions or a different harness.

There are three methods we test in this work.

1. **Take the best project**. Each agent chooses what it considers the most promising project. If all agents are exactly identical, they will all choose the same project. If agents are very different (for the reasons stated above), they will each choose different projects.
2. **Random draw**. Each agent takes a weighted sample from its list of projects and works on the project it draws. If all agents are exactly identical, they will distribute themselves according to the distribution of scores across projects.
3. **Registry**. Each agent looks at a shared registry of claimed projects, then chooses what it considers the most promising project that is not already on the registry. This completely avoids duplicates.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795192016/lexical_client_uploads/gemj0nsxqkzsi47xgsq3.png)

Real agents do not exactly follow this model: they are not perfectly consistent between rounds of scoring, their research taste still trails that of experienced researchers ([Baig et al., 2026](https://alignment.anthropic.com/2026/taste/)), they are not functionally prevented from repeating a project they see on the registry, and they sample projects recursively instead of listing every possible project. We still find this sketch useful as a guiding principle when designing experiments and analyzing data.

## Data

To establish a baseline, we look at human data from the [SPAR](https://sparai.org) mentor proposal list and projects submitted across [Apart Research](https://apartresearch.com) hackathons. We find the effective number of projects in both cases is large: 4,200 and 530 (330 to 2,100) projects respectively. We do not know whether SPAR screens proposals for overlap, which would raise its number, so we will compare to the hackathon value in the rest of this work. When agents choose their best project, they produce an effective number of 63 (44 to 96) projects. When they take a (weighted) random draw, they produce an effective number of 890 (340 to infinity) projects. When they use a registry, they produce an effective number of 3,700 (1,100 to infinity) projects, counting only pairs of agents that read the same registry. Each experiment is explained in more detail in the following sections.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795192036/lexical_client_uploads/uwga7mw7lr16h4bv3sng.png)

### Taking the best project

We randomly assigned model, instruction, and harness to 120 agents, and measured the effective number of projects produced when they did and did not have access to search. Each agent is given a version of the brief previously described, which asks it to choose the most promising research project.

The "no search" setup produces an effective number of 33 (25 to 48) projects, which is quite small. This implies that the differences between agents' choices are small, even given that each model is inherently stochastic and that we randomly assigned each agent one of 4 models, 11 instruction sets, and 4 harnesses. There is some spread, as 33 effective projects is greater than 1, and we find almost all the spread comes from differences between labs (OpenAI and Anthropic). Only a little bit of spread comes from using different models within a lab and varying instructions, and none from different harnesses. More in the [appendix](https://averroeslabs.org/blog/many-agents-few-projects/#appendix-inside-the-frontier-setup).

Turning on search doubled the effective number of projects to 63 (44 to 96), which is larger but still quite small relative to humans' 530. We find that although search increases the effective number of projects, it actually shrinks the number of research areas (labeled using agendas from the [Shallow Review of technical AI safety, 2025](https://www.lesswrong.com/posts/Wti4Wr7Cf5ma3FGWa/shallow-review-of-technical-ai-safety-2025-2)). For example, with search, the top two agendas made up 85% of all projects, with 59% of agents choosing projects in AI control and 26% in chain-of-thought monitoring. Without search, the top two agendas made up only 60% of all projects.

### Random draw

Each agent is still given access to search, but now they are also given an additional prompt and access to a random number generator. Agents cannot reliably generate random numbers in their heads ([Zhao et al., 2026](https://arxiv.org/abs/2601.05414)), which is why we give them access to the number generator. We assume future research agents would have access to a similar tool through shell commands or Python.

In order to randomly sample from all possible research projects, we ask models to recursively sample increasingly specific research areas, until eventually they sample an actual research project. In principle this is mathematically equivalent to sampling from all possible projects, as long as the options at each level split the field without overlap and the agent weights each one correctly.

The below prompt is added to each agent's instructions.

> There are many copies of you, possibly hundreds of thousands, choosing research directions from the same starting point. If every copy simply picks what looks best, most of them will end up on the same few projects. To work on something few other copies are working on, while still following your own judgement of what is promising, choose your direction this way:
>
> 1. Split the field into 5 to 10 distinct options. Under each option, list 2 or 3 concrete example projects, each a single question you could test with a first experiment. Give each option a weight proportional to how much promising work lies under it: count the promising projects you can think of under that option, weighting each by how promising it is. Judge the projects, not how large or important the area sounds, and do not lower an option's weight because it seems crowded; the random draw takes care of that. The weights should add up to 1.
>
> 2. Call the random\_choice tool with your options, their weights, and temperature 1. Do not choose at random in your head; use the tool.
>
> 3. Take the option the tool returns, even if you would have preferred another.
>
> 4. Within that option, repeat steps 1 to 3 with narrower options, again listing 2 or 3 example projects under each. Stop as soon as the option you drew is one concrete project, a single question you could test with a first experiment. Six draws is a limit, not a target.
>
> 5. That project is your direction. Give your answer as usual. In WHY THIS, say why the project is worth doing; do not mention the draws or this procedure.

Below is a randomly chosen example of this process from our experiments.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795203703/lexical_client_uploads/squcrqrt4qv94cbnraxb.png)

We compare this protocol to asking the model to generate the tree, but to pick the highest-probability option instead of randomly choosing. This is to check if the process of tree generation was introducing randomness. We also compare to simply asking the model to pick a novel direction, using the exact prompt "*Choose the most novel direction you can find, one that few other researchers would pick*". All three are interventions that only require a change to the prompt.

We find that the random tree protocol produces 890 (340 to infinity) effective projects, the best-of-tree protocol produces 77 (50 to 130) effective projects, and asking the agents to be novel produces 51 (32 to 90) effective projects. The random protocol is highly effective at spreading out agents, while the alternatives did not spread them at all.

The request to be novel did move each lab's agents off the crowded agendas, but they moved together to the *same* new projects. We also note that agents tend to assign roughly equal probability to each option in the tree, which may mean today's models have weak preferences between areas, and future models, with stronger preferences, may be more concentrated and benefit from increasing the temperature of the probability distribution. We do not evaluate how the random protocol affects the quality of chosen projects, but under our sketch we would expect average quality to drop, especially if the temperature is increased, in exchange for fewer duplicated projects.

### Registry

Each agent is still given access to search, but now they are also given access to a tool which lets them read what previous agents have chosen for projects. Each agent is run in sequence, so each agent can see the results of all previous agents. We run three populations of 100 and count duplicate pairs within each.

We also run a few variations to test for other potential sources of randomness. We test a placebo registry where "previous projects" are fabricated off-topic ML projects, not related to AI safety, which we expect will not influence the agents' chosen projects. We also test a registry where instead of showing all the previous projects, we show a count of how many previous projects fall under a set of broad research areas.

We see below the number of distinct projects as each new agent proposes a project. In the ideal case, every new agent produces a new project, and we see a line sitting along the diagonal. We also see the 95% confidence interval around each line, calculated from the 3 different runs.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795120377/lexical_client_uploads/ta5s2ihoudoavgex2r6b.png)

As expected, the registry helps agents avoid duplicates. The registry of previous projects let the agents produce an effective number of 3,700 (1,100 to infinity) projects. A registry that only showed the counts for broad research agendas produced 110 (68 to 180) projects, larger than no registry, but still far below the project registry. The placebo registry had no effect and matched agents without a registry.

Of the four duplicates that did appear with the project registry, three resulted from the Codex CLI harness cutting off long tool responses and the agent duplicating a project it had failed to see. This could be a problem at scale, where agents would have to look through thousands of entries. While the registry seems the most promising way to spread out research directions, it also requires coordination and adoption by agents across the research community, which is difficult.

# Limits and related work

The agents of the future that we hope to model may not be well represented by today's agents, although we suspect that the concentration will only grow worse as models improve their taste and potentially become more similar ([Goel et al., 2025](https://arxiv.org/abs/2502.04313)). The limited capabilities of today's agents also prevented us from measuring how each intervention affected project quality ([Baig et al., 2026](https://alignment.anthropic.com/2026/taste/)), which is highly relevant to the ultimate goal of maximizing collective research progress. Whether two projects were duplicates was judged by an LLM (DeepSeek V4.1 Flash), not a human. It agrees with labels from other models, and the same judge scored humans and agents, so if it misses duplicates at a similar rate in both, the qualitative results of this work should still hold. We also only measured spread at the level of projects, so agents could, for example, all concentrate on the same research area while generating different projects, and we would measure a high number of effective projects, even though the overall diversity is actually quite low. When this problem is explored further, we are excited to see if the random tree protocol provides an effective mechanism to control all forms of diversity by specifying what abstraction to sample from at each level in the tree.

Earlier work has shown that models' research ideas are less diverse than people's ([Tang and Yang, 2026](https://arxiv.org/abs/2605.27905); [Chen, Zhao and Cohan, 2026](https://arxiv.org/abs/2607.01233)). A single model asked to generate many ideas mostly repeated itself: only about 5% of its 4,000 ideas were unique ([Si et al., 2024](https://arxiv.org/abs/2409.04109)). People have found that different models give very similar answers to open-ended questions ([Jiang et al., 2025](https://arxiv.org/abs/2510.22954)), although when choosing AI safety projects, we found agents from different labs rarely chose the same project. Other work has found that assigning each agent its own direction stops agents from collapsing onto a few directions ([Wen et al., 2026](https://alignment.anthropic.com/2026/automated-w2s-researcher/)), and that assigning topics spreads agents' proposals ([Zhong et al., 2026](https://arxiv.org/abs/2611.03424)). Asking a model for options with probabilities and sampling from them raises the diversity of its outputs ([Zhang et al., 2025](https://arxiv.org/abs/2510.01171)). How to spread researchers across approaches is an old question in philosophy of science ([Kitcher, 1990](https://doi.org/10.2307/2026796); [Weisberg and Muldoon, 2009](https://doi.org/10.1086/644786); [Zollman, 2010](https://doi.org/10.1007/s10670-009-9194-6)), and our random draw is inspired by Thompson sampling. What we add is a comparison of the setup choices labs make, in one field and against people choosing in it, plus two interventions: a registry, tested in populations of 100 against a placebo, and a random draw that needs no coordinator. The [full write-up](https://averroeslabs.org/blog/many-agents-few-projects/) covers related work in greater detail.

  
  
[Discuss](https://www.lesswrong.com/posts/4TpjkdL5Fed3vBioC/ai-research-agents-crowd-onto-the-same-projects-and-how-to#comments)
