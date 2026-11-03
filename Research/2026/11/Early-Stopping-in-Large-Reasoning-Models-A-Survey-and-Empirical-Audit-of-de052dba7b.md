---
title: "Early Stopping in Large Reasoning Models: A Survey and Empirical Audit of Efficiency and Reliability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00166"
tags: ["早停", "推理模型", "TITE"]
---

# Early Stopping in Large Reasoning Models: A Survey and Empirical Audit of Efficiency and Reliability

综述并实证审计大推理模型早停方法，提出TITE效率指标并检验答案可靠性。

[阅读原文](https://arxiv.org/abs/2611.00166)

## 内容

arXiv:2611.00166v1 Announce Type: new
Abstract: Large reasoning models can improve accuracy by generating longer reasoning traces, but some of this computation may be unnecessary. Early-stopping methods aim to stop once enough reasoning is available to answer. Evaluating these methods requires accounting for the cost of deciding when to stop and the reliability of the resulting answer. We evaluate different methods across five reasoning models on mathematical and scientific reasoning, code generation, and factuality tasks by using a shared rollout replay protocol. We introduce Target-Integrated Token Efficiency (TITE) to measure efficiency relative to the oracle across accuracy targets. We also examine correctness at later exit positions, transfer across models and tasks, post-stop reasoning continuation, and retained justification quality. In our experiments, correctness can decrease at later positions beyond what the fitted decoding-noise model predicts. Reliability checks also reveal continued reasoning after forced termination and weaker supporting reasoning in some correct early-stopping outputs. The implementation can be found in https://github.com/hung20gg/audit-early-stopping.
