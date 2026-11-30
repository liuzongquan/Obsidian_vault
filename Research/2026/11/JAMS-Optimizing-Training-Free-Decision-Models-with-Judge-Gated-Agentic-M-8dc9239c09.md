---
title: "JAMS: Optimizing Training-Free Decision Models with Judge-Gated Agentic Middleware Search"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37474"
tags: ["JAMS", "决策模型", "Agent搜索"]
---

# JAMS: Optimizing Training-Free Decision Models with Judge-Gated Agentic Middleware Search

提出判决门控的Agent式决策流程搜索JAMS，单一流程可迁移至五个开源模型与六个新任务，平均分从51.9%升至60.0%且快5.3倍。

[阅读原文](https://arxiv.org/abs/2611.37474)

## 内容

arXiv:2611.37474v1 Announce Type: new
Abstract: Decision models map an input and a predefined set of options to a probability distribution over those options; they power classification, routing, scoring, and verification in software systems, and the recent release of Jev has drawn wide attention to this model class. Training-free methods build such models directly from off-the-shelf language models, so that practitioners can use increasingly capable base models immediately, without collecting data or training. Existing training-free methods, however, only adapt the base model to the decision format through a fixed, hand-designed procedure and leave the procedure itself unoptimized, although this choice alone substantially changes decision quality and cost. We propose Judge-gated Agentic Middleware Search (JAMS), which treats the decision procedure as the object of optimization: a coding agent iteratively proposes and refines candidate procedures, an independent judge admits only candidates that genuinely rely on the model rather than on task-specific rules, and the search retains the candidates with the best quality-efficiency trade-offs. A single procedure discovered on one model transfers unchanged to five open models and six unseen tasks, raising the average score from 51.9% for LLM2Jev to 60.0% while running 5.3 times faster, and attains the highest average score among all evaluated training-free methods on every model.
