---
title: "Discovering mathematical concepts through a multi-agent system"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.04528"
tags: ["多智能体", "数学发现", "同调"]
---

# Discovering mathematical concepts through a multi-agent system

提出多智能体框架自主提出猜想并尝试证明，在多面体数据上自主恢复同调概念，显著优于消融版本。

[阅读原文](https://arxiv.org/abs/2603.04528)

## 内容

arXiv:2603.04528v3 Announce Type: replace
Abstract: Mathematical concepts emerge through an interplay of processes, including experimentation, efforts at proof, and counterexamples. In this paper, we present a new multi-agent framework for computational mathematical discovery based on this observation. Our system poses its own conjectures and then attempts to prove them, making decisions informed by this feedback and an evolving data distribution. Inspired by the history of Euler's conjecture for polyhedra and an open challenge in the literature, we benchmark on the task of autonomously recovering the concept of homology from polyhedral data and knowledge of linear algebra. The system (which can be LLM-free) completes this proof-of-principle learning problem. Importantly, the experiments are ablations, statistically testing the value of the complete dialectic. Our system significantly outperforms ablated counterparts in using the relevant invariants, particularly those which are difficult to spot through naive pattern detection (e.g. Betti numbers). We also benchmark against modern LLMs. Despite their impressive problem-solving ability and extensive training in the relevant concepts, they struggle on a similar inductive reasoning problem. All this supports our main claim: that the optimisation of the right combination of local processes plays an important role in generating well-aligned notions of mathematical interestingness.
