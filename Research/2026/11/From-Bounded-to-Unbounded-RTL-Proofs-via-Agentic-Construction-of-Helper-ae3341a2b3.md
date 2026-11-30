---
title: "From Bounded to Unbounded RTL Proofs via Agentic Construction of Helper Assertions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35233"
tags: ["RTL形式验证", "Agent", "辅助断言"]
---

# From Bounded to Unbounded RTL Proofs via Agentic Construction of Helper Assertions

论文用Agent自动构建辅助断言跨越RTL证明瓶颈，13个设计族587个性质平均证明率80.5%，优于最强基线36.4%。

[阅读原文](https://arxiv.org/abs/2611.35233)

## 内容

arXiv:2611.35233v1 Announce Type: new
Abstract: Constructing helper assertions is a major challenge in scaling formal verification (FV) to complex RTL designs. Target properties can remain unresolved even if running the engine for months, and recent LLM-based approaches have had limited success on large designs. We study this challenge through proof graphs that capture dependencies among target properties and helper assertions. Our analysis identifies three recurring failure modes of LLM agents. To address them, we combine behavioral modeling and spurious-loop search to construct proofs with high depth and dense connectivity. We further define a progress measure on the proof graph and use it as a dense reward to train a customized model. Across 587 target properties spanning 13 design families, our approach proves 80.5% of targets on average across families, compared with 36.4% for the strongest baseline. It is also the only evaluated method to prove all 104 targets of a 68.4K-line production design. On production targets, helper-strengthened proofs have a median checking time of 7.3 minutes, while the proof engine alone leaves these targets unresolved after 12 hours.
