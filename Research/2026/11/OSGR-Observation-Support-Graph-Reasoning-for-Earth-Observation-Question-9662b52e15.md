---
title: "OSGR: Observation-Support Graph Reasoning for Earth Observation Question Answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04301"
tags: ["OSGR", "地球观测问答", "图推理"]
---

# OSGR: Observation-Support Graph Reasoning for Earth Observation Question Answering

提出OSGR两阶段框架，将GPT-4o在Earth-Bench等基准准确率从49.3%提至63.7%。

[阅读原文](https://arxiv.org/abs/2611.04301)

## 内容

arXiv:2611.04301v1 Announce Type: new
Abstract: Answering geographic queries over Earth observation (EO) archives requires solving a joint retrieval-and-derivation problem under strict spatiotemporal constraints. Existing LLM agents fail to ground observation items or suffer from search-space explosion. We propose OSGR, a two-stage framework that factorizes this search into offline symbolic concept deduction and online Relation-Conditioned Grounding. OSGR leverages an offline Observation-Support Graph to deduce valid target-to-result support paths at the concept level, and applies spatiotemporal compatibility kernels to instantiate grounded observation-item sets. On Earth-Bench and DisasterM3-Reason, OSGR improves GPT-4o accuracy from 49.3\% to 63.7\% while reducing the execution-step ratio from 2.9 to 2.5.
