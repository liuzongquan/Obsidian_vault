---
title: "[Project Idea] Modulating \"goal-directedness\" in LLMs"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 70
published: "2026-12-04T15:54:21+08:00"
link: "https://www.lesswrong.com/posts/CWkCnPk6v6x2pMTbY/project-idea-modulating-goal-directedness-in-llms"
tags: ["目标导向性", "LLM评测", "SPAR项目"]
---

# [Project Idea] Modulating "goal-directedness" in LLMs

作者提出研究LLM目标导向性的项目提案，梳理已有度量方法并设想调节手段。

[阅读原文](https://www.lesswrong.com/posts/CWkCnPk6v6x2pMTbY/project-idea-modulating-goal-directedness-in-llms)

## 内容

*The following is a project proposal I've been mulling over for this round of* [*SPAR*](https://sparai.org/)*. It's a bit out of my usual wheelhouse and I'm very uncertain about it; happy to be roasted here!*

As AIs have become more capable, they've become more "agentic" and "goal-directed", and this is a source for a lot of risks. But capability != goal-directedness, and it would be nice to be able to measure the latter, and ultimately influence it. Why?

Suppose we could make AIs that are particularly goal-directed, *without* being that capable. Then they would be less able to subvert our evaluations, allowing us to [better study scheming in the wild](https://blog.redwoodresearch.org/p/prospects-for-studying-actual-schemers).

From what I could find, there are at least a few decent ways people have measured goal-directedness in LLMs:

a) [Everitt et al. (2025)](https://arxiv.org/abs/2504.11844) operationalize this as a model's propensity to string together its individual capabilities toward a given outcome. Namely, if two models are equally skilled at the subtasks required for a larger task, but one model is still better at the larger task, then it is more goal-directed.

b) [Mazeika et al. (2025)](https://arxiv.org/abs/2502.08640) prompted models for their pairwise preferences, and measured the transitivity of their preference ordering simply by counting the number of cycles. This corresponds to how much their preferences approximate the [VNM ideal](https://en.wikipedia.org/wiki/Von_Neumann%E2%80%93Morgenstern_utility_theorem).

c) [Arike et al. (2025)](https://arxiv.org/abs/2505.02709) gave the model a specific goal in-context, exposed it to competing objectives and pressures in the course of running it for 100,000 tokens, and measured the amount of "goal drift".

d) (Maybe) We could also take the METR time horizon scores, "normalized" by general capabilities as measured by ECI.

These suggest ways of making the models more goal-directed:

1) [Everitt et al. (2025)](https://arxiv.org/abs/2504.11844): Directly RL on full task completion, but only for tasks where it can complete all the subtasks.

2) [Mazeika et al. (2025)](https://arxiv.org/abs/2502.08640): Whenever the model picks "A > B", after previously reporting both "B > C" and "C > A", penalize it.

3) [Arike et al. (2025)](https://arxiv.org/abs/2505.02709): Directly train to minimize goal drift.

First of all, we can check whether fine-tuning for any one of these leads to gains in the other two metrics:

* If so, this suggests these metrics are all measuring a similar thing.
* If not, then perhaps we've decomposed agency into multiple pieces, or at least given evidence that it's not so monolithic.

Either outcome seems pretty interesting for how we think about agency. Much of early-stage science consists of simply teasing out which variables are causally related to each other, and most of the best empirical safety work has been of the form "if we fine-tune on X, does it affect Y?" (e.g. [narrow-to-broad misalignment](https://www.lesswrong.com/posts/ifechgnJRtJdduFGC/emergent-misalignment-narrow-finetuning-can-produce-broadly)).

Anyways, there are also a couple additional ways we can try to make the models more goal-directed:

4) Fine-tune on agency self-help books, or synthetic docs describing how LLMs are very persistent.

5) Scaffold the model to be more agentic, then distill the model on these outputs.

So we have five plausible ways of training in "goal-directedness" without instilling new capabilities, and three fairly independent ways of checking whether these work. This seems like it could help move some of the basic questions about agency into the empirical realm, while also pointing a way toward building dumb schemers. What am I missing?

  
  
[Discuss](https://www.lesswrong.com/posts/CWkCnPk6v6x2pMTbY/project-idea-modulating-goal-directedness-in-llms#comments)
