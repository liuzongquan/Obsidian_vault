---
title: "Early Stopping in Large Reasoning Models: A Survey and Empirical Audit of Efficiency and Reliability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00166"
tags: ["提前停止", "推理模型", "TITE"]
---

# Early Stopping in Large Reasoning Models: A Survey and Empirical Audit of Efficiency and Reliability

综述并实测10种大推理模型提前停止方法，发现难以兼顾准确率与Token成本。

[阅读原文](https://arxiv.org/abs/2611.00166)

## 内容

arXiv:2611.00166v3 Announce Type: replace
Abstract: Large reasoning models improve problem-solving accuracy through extended reasoning, but the resulting token cost motivates methods that stop generation before the reasoning trace is complete. However, reducing reasoning length does not necessarily yield efficient and reliable answers: stopping decisions introduce additional computation, and truncated reasoning may not adequately support the final answer. In this paper, we review early-stopping methods according to the information used to determine when to stop and conduct an empirical audit of ten methods across five reasoning models and eight benchmarks. We use a common replay protocol to compare methods on the same reasoning trajectories and account for tokens generated during both verification and answering. We introduce Target-Integrated Token Efficiency (TITE) to summarize accuracy gains and token cost relative to direct answering and a discrete-budget hindsight oracle. Our results show that the evaluated methods struggle to balance accuracy and token cost, particularly on coding and factuality tasks, with no method consistently dominating across settings. Randomized exit experiments on selected models and benchmarks reveal correctness reversals exceeding those predicted by a fitted decoding-noise baseline. Reliability analyses further identify signs of continued reasoning after forced termination and weaker justification in some correctly answered cases. These findings highlight the need to assess early stopping jointly through token cost, correctness stability, and the adequacy of retained reasoning. The implementation can be found in https://github.com/hung20gg/audit-early-stopping.
