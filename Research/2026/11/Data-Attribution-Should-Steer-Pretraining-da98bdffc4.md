---
title: "Data Attribution Should Steer Pretraining"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19698"
tags: ["数据归因", "预训练数据", "立场论文"]
---

# Data Attribution Should Steer Pretraining

立场论文主张数据归因应产出可复用的数据属性准则来指导预训练，并提出可证伪的对比实验设计。

[阅读原文](https://arxiv.org/abs/2611.19698)

## 内容

arXiv:2611.19698v1 Announce Type: cross
Abstract: Pretraining data curation decides what a model learns from, yet what makes a document worth learning from depends on what the model already knows. Influence-driven selectors already rank documents to improve one run; we argue that training-data attribution should steer pretraining by identifying testable data properties that become reusable curation criteria, evaluated on new data against cheaper selectors at matched total cost, discovery included. A document ranking is consumed by the run it was computed for, whereas an explained data property can be tested across corpora and checkpoints, especially where familiar quality signals diverge from measured usefulness. Because historical contribution, an understandable explanation, and future data value require distinct evidence, we specify a feedback loop that interprets attributed sources, tests candidate data changes, and states for five claim types what evidence each requires and what none establishes. We close with a falsifiable comparison against perplexity, classifier, and mixing baselines at equal total compute.
