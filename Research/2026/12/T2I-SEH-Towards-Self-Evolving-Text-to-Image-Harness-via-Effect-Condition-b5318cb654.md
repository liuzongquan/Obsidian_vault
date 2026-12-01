---
title: "T2I-SEH: Towards Self-Evolving Text-to-Image Harness via Effect-Conditioned Harness Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38781"
tags: ["T2I-SEH", "文生图", "自进化"]
---

# T2I-SEH: Towards Self-Evolving Text-to-Image Harness via Effect-Conditioned Harness Learning

提出效应条件化的自进化文生图壳架，判断何时干预与是否采信历史经验，在五个生成器上降低动作成本。

[阅读原文](https://arxiv.org/abs/2611.38781)

## 内容

arXiv:2611.38781v1 Announce Type: new
Abstract: Text-to-image (T2I) generation has recently been exploring a shift from conventional single-shot model invocation towards agentic systems, but its runtime control relies heavily on certain predefined strategies. The self-evolving paradigm presents a promising direction; nevertheless, existing approaches still depend on accurate state interpretation and reliable experience transfer. We propose T2I-SEH, a self-evolving T2I harness that aims to determine when prior experience can be leveraged and to what extent it could influence subsequent actions. The core design is Effect-Conditioned Harness Learning (ECHL) which quantifies paired intervention gains, weights well-supported historical effects according to similarity and uncertainty, and yields cost-aware diagnostic beliefs. This formulation emphasizes relevant and reliable experience, while preserving prior beliefs when sufficient evidence is unavailable. ECHL then integrates cost-adjusted utility bounds with Monte Carlo estimates to determine whether to intervene, acquire additional evidence, or retain the current image. Finally, diagnostic generations refine action-specific beliefs and consolidate observed effects for future reuse. Experiments on the compositional generation task across five architecturally diverse T2I generators demonstrate that T2I-SEH enables more effective intervention selection at substantially lower action cost. In addition, when the task aligns with available interventions, resulting benefits transfer into improved generation quality effectively as reflected in GenEval 2 scores. Furthermore, evaluations on CoReBench and DPG-Bench show T2I-SEH's robustness to the task-intervention mismatch by selectively exploiting residual cross-task utility when beneficial and otherwise defaulting to the null intervention at negligible action cost.
