---
title: "Inferring cognitive profiles with cognition-conditioned deep inverse planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04336"
tags: ["CCDIP", "逆向规划", "认知建模"]
---

# Inferring cognitive profiles with cognition-conditioned deep inverse planning

提出认知条件深度逆向规划CCDIP，从行为中恢复子任务策略与个人认知参数。

[阅读原文](https://arxiv.org/abs/2612.04336)

## 内容

arXiv:2612.04336v1 Announce Type: new
Abstract: Bounded rationality proposes that humans think and act as best they can given limited cognitive resources. For example, to solve complex problems, people routinely engage in subtasking, in which they chain together solutions to simpler subtasks. But the boundedly rational solution to a task depends on a person's cognitive profile, the individual factors that determine what they find rewarding or cognitively effortful. This makes it hard to use bounded rationality to analyze human behavior in naturalistic tasks, as it requires computing optimal solutions under many different candidate profiles. Our method, cognition-conditioned deep inverse planning (CCDIP), addresses this by training a single hierarchical policy that takes cognitive parameters as input and yields tractable action likelihoods. By inverting this forward model, we can then recover people's subtasking strategies and cognitive profiles from their behavior. In simulation, CCDIP recovers parameters of agents with known profiles. On a new dataset of participants performing a driving task (N = 39, ~345,000 timesteps), CCDIP shows that attentional factors are needed to explain behavior and reveals stable individual differences in cognitive parameters. CCDIP thus offers a route to theory-driven, interpretable cognitive modeling in naturalistic tasks where traditional approaches do not scale.
