---
title: "SwarmRSI: Recursive Self-Improvement through Evolving Scientific Agent Swarm"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20431"
tags: ["SwarmRSI", "智能体集群", "递归自我改进"]
---

# SwarmRSI: Recursive Self-Improvement through Evolving Scientific Agent Swarm

提出SwarmRSI框架，通过反馈引导的集群变异与互补重组实现科研智能体递归自我改进，在OpenProblems等基准取得SOTA。

[阅读原文](https://arxiv.org/abs/2610.20431)

## 内容

arXiv:2610.20431v1 Announce Type: cross
Abstract: Recursive self-improvement (RSI) in scientific research aims to improve agents' research capabilities through their own experimental experience. Scientific agent swarms can combine evidence and implementations from different research directions to guide their agents' subsequent experiments. However, poor experimental results can leave unclear whether to revise a hypothesis or its implementation, while overall program scores can hide components useful to other agents. To address these challenges, we introduce SwarmRSI, a framework that evolves scientific agent swarms for recursive self-improvement. We devise Feedback-Guided Swarm Mutation to refine hypotheses and their implementations using experimental feedback from other agents. We also propose Complementary Swarm Recombination to reuse retained hypotheses and complementary program components across agents, allowing partial results to support new research. Recursive Swarm Evolution integrates both mechanisms into a feedback loop, using new experimental evidence to guide subsequent research. Experiments on OpenProblems, NatureBench and MLE-Bench Lite demonstrate SwarmRSI's state-of-the-art (SOTA) performance. Further evaluations show that accumulated research experience improves performance on held-out tasks. Biologists also reproduce its programs for follow-up biological analyses.
