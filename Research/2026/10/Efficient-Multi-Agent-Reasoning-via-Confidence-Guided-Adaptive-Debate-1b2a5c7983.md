---
title: "Efficient Multi-Agent Reasoning via Confidence-Guided Adaptive Debate"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16343"
tags: ["LASE", "多智能体辩论", "自适应辩论"]
---

# Efficient Multi-Agent Reasoning via Confidence-Guided Adaptive Debate

提出LASE领导者自适应结构化交互框架，仅在非中性区间启用辩论，以近单智能体成本达多智能体性能。

[阅读原文](https://arxiv.org/abs/2610.16343)

## 内容

arXiv:2610.16343v1 Announce Type: new
Abstract: Multi-agent debate has shown promise for improving the reasoning of large language models, yet recent theory suggests its benefits are highly regime-dependent. While interaction can amplify informative signals under corrective conditions, symmetric debate dynamics are neutral in expectation, often making majority voting preferable. We reconcile these views by arguing that debate is effective only when invoked at the right time and with appropriate structure. Based on this insight, we propose LASE: Leader-Adaptive Structured Engagement, a leader-centric multi-agent debate framework that selectively engages interaction only in non-neutral regimes. LASE introduces an asymmetric leader-supporter architecture that enables directed information flow and selective signal amplification, while defaulting to simple aggregation otherwise. Experiments across diverse reasoning benchmarks show that LASE achieves multi-agent-level performance with near single-agent token cost, substantially improving efficiency over static debate and voting baselines.
