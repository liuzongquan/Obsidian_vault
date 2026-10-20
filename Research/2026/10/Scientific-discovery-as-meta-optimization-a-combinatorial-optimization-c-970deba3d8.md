---
title: "Scientific discovery as meta-optimization: a combinatorial optimization case study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.26728"
tags: ["元优化", "共识目标聚合", "3-SAT"]
---

# Scientific discovery as meta-optimization: a combinatorial optimization case study

将科学发现形式化为元优化，提出LLM生成目标函数的共识聚合，在3-SAT算法发现中比调优基线减少38倍以上积分步数。

[阅读原文](https://arxiv.org/abs/2606.26728)

## 内容

arXiv:2606.26728v2 Announce Type: replace
Abstract: Scientific discovery is fundamentally an optimization problem, defined by a vast ``state space'' of theories and experiments, and an evaluation criterion based on quality, novelty, and validity. Large language models (LLMs) have enabled automated exploration of this state space, but we argue that simultaneous modification of the evaluation criteria is equally important. Here, we propose formalizing research as meta-optimization, where the optimization objective itself is also being optimized. Our key contribution is ``consensus objective aggregation,'' where a portfolio of LLM-generated objective functions is combined via correlation-weighted voting, allowing the evaluation criterion to evolve alongside the solutions. We apply this framework to algorithm discovery for planted 3-SAT problems based on digital memcomputing machines. The leading solver from the consensus search reduces median integration steps by more than $38\times$ relative to a tuned baseline at 2,560 variables. Objective ablations show that a well-chosen fixed expert objective can also discover strong solvers, while consensus supplies a stable ranking that mitigates reward hacking behaviors. By bringing objective engineering into the discovery loop, this framework offers a practical route toward more adaptable automated research.
