---
title: "Conditional Multi-Event Temporal Grounding in Long-Form Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.15320"
tags: ["CoMET-Agent", "时序定位", "长视频"]
---

# Conditional Multi-Event Temporal Grounding in Long-Form Video

发布CoMET-Bench并提免训练CoMET-Agent，多事件条件时序定位F1@0.5提升6.1%。

[阅读原文](https://arxiv.org/abs/2606.15320)

## 内容

arXiv:2606.15320v2 Announce Type: replace
Abstract: Multimodal large language models have made rapid progress in video temporal grounding, yet real-world applications routinely require localizing every event that satisfies compositional temporal and spatial conditions. Existing benchmarks fall short: they localize only a single moment per query, count without temporal conditions, or treat grounding and counting as disjoint tasks. We introduce CoMET-Bench for Conditional Multi-Event Temporal Grounding in long-form video, comprising 2789 queries over 600 videos averaging 33.8 minutes across five real-world domains, with each query composed from 4 temporal conditions, 3 spatial conditions, and a dedicated negative-query subset. We further propose a unified evaluation protocol jointly measuring counting, grounding, and negative-query recognition, including a new Rejection-F1 metric that prevents trivial gaming by lazy "always-empty" models. Benchmarking a broad suite of MLLMs, agent-based, and grounding-specialized methods reveals that existing approaches remain far from solving this task. Building on these findings, we propose CoMET-Agent, a training-free agentic framework that reformulates the task as structured search-and-aggregate, improving F1@0.5 by 6.1% over GPT-5 purely through structural reasoning. Failure analysis further surfaces three open directions: fine-grained entity tracking, position-uniform retrieval, and causal event pairing.
