---
title: "Rethinking Task Success for Embodied LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38531"
tags: ["ALFWorld", "具身Agent评测", "Lookout"]
---

# Rethinking Task Success for Embodied LLM Agents

发现ALFWorld可用几乎不观察的固定路线脚本全部解出，提出Lookout协议以区分感知与例行套路。

[阅读原文](https://arxiv.org/abs/2611.38531)

## 内容

arXiv:2611.38531v1 Announce Type: new
Abstract: Trained language agents complete about 90% of the household tasks in ALFWorld, a benchmark of embodied text games. Top-leading solutions attribute these gains to better trajectory data and credit assignment, and read the success rate as evidence that the agent acts on what it observes. However, we find that ALFWorld can be solved with almost no observation: a script that visits receptacles in an order fixed by training-set frequencies and checks one fact per stop, whether the target is present, solves all unseen games. More importantly, even this fact need not be observed, since the list of admissible actions that trained agents receive at every step contains it. Success rate thus cannot distinguish an agent that perceives from one that follows a routine. We introduce Lookout, an evaluation protocol that measures what an agent reads by editing the observation and the action list separately and by perturbing episodes in ways a routine cannot absorb. Specifically, applied to six open models, it shows that the strongest still solves 75% of unseen games with every observation emptied, almost never retries an action that the environment reports as failed, and loses 27 points of success when told a false location.
