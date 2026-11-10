---
title: "What Do Collusion Probes Read? Three Pitfalls in Evaluating Multi-Agent Collusion Monitors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10620"
tags: ["合谋探针", "多智能体监控", "AUROC 0.61"]
---

# What Do Collusion Probes Read? Three Pitfalls in Evaluating Multi-Agent Collusion Monitors

发现激活探针主要检测到「被指示合谋」，去掉指令后AUROC从1.00降至0.61。

[阅读原文](https://arxiv.org/abs/2611.10620)

## 内容

arXiv:2611.10620v1 Announce Type: cross
Abstract: Activation probes look like near-perfect monitors for secret collusion among large language model (LLM) agents. We show that they mostly detect that an agent was told to collude, not that it decided to. Our benchmark (2,500 committee and 1,476 code-review episodes) adds agents who receive the collusion instruction and refuse it, separating instruction from decision. Published detectors barely tell colluders from these refusers, and our best probe separates them mostly by reading the instruction: without it, agent AUROC falls from 1.00 to 0.61. Two further pitfalls inflate reported results: scored after the vote, a rule that only reads the votes reaches AUROC 0.990 but finds nothing before it; and in 57% of attempts no colluder argues for the target in public. The decision is still there: a probe trained on agents' own choices reads it (AUROC 0.73 without the instruction), and probes find colluders whose goal was fine-tuned into the weights (AUROC 0.995; pre-registered). We turn the controls into a protocol for testing any collusion monitor, and adapt scan statistics into an online monitor for groups of any size.
