---
title: "SpecEvo: Speculative Evolution with Large Language Models for Cost-Efficient Scientific Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28706"
tags: ["SpecEvo", "多LLM协作", "科学发现"]
---

# SpecEvo: Speculative Evolution with Large Language Models for Cost-Efficient Scientific Discovery

提出SpecEvo多LLM框架，轻量模型探索、前沿模型干预，降低科学发现API成本达80%。

[阅读原文](https://arxiv.org/abs/2610.28706)

## 内容

arXiv:2610.28706v1 Announce Type: new
Abstract: LLM-driven evolutionary search is a promising paradigm for scientific discovery, but existing methods remain costly and slow, often applying expensive reasoning uniformly while underusing evidence from failed, redundant, and saturated trials. We introduce Speculative Evolution (SpecEvo), a multi-LLM framework that coordinates lightweight and frontier models through continual consolidation of search evidence. Lightweight models power both parallel Speculators, which generate and refine candidate programs, and an Advisor, which distills accumulated successes, failures, and saturated directions into persistent guidance for subsequent exploration. At sparse checkpoints, a frontier-model Navigator inspects the evolving population and intervenes through synthesis, surgical refinement, or reframing according to search stagnation. This speculate-then-consolidate workflow delegates routine exploration and evidence consolidation to inexpensive models while reserving frontier reasoning for strategic interventions whose benefits extend across many subsequent low-cost evaluations. Across 176 tasks spanning four scientific and algorithmic discovery domains, SpecEvo matches or outperforms frontier-model baselines while reducing API cost by up to 80%, achieves up to 1.5x greater evaluation efficiency than cost-efficient baselines on equation discovery, and improves over the strongest CO-Bench baseline by 3.8%. These results support trajectory-conditioned model coordination as an effective approach to cost-efficient scientific discovery.
