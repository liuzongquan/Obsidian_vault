---
title: "Relational Semantic Grounding for Test-Time Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14721"
tags: ["SEGA", "测试时发现", "语义接地"]
---

# Relational Semantic Grounding for Test-Time Discovery

论文提出SEGA框架，用LLM生成属性描述并做关系语义接地，将测试时发现的匿名簇转化为可解释语义概念。

[阅读原文](https://arxiv.org/abs/2610.14721)

## 内容

arXiv:2610.14721v1 Announce Type: new
Abstract: Test-Time Discovery (TTD) aims to recognize known classes and detect novel ones from a continuous unlabeled test stream after deployment. Existing TTD methods mainly rely on visual clustering or prototype comparison, and can only assign anonymous labels to discovered classes, leaving them difficult to interpret in open-world applications. In this paper, we propose SEGA, a Semantic Grounding with Attributes framework for TTD. SEGA leverages large language models to generate attribute-rich descriptions for known classes and constructs an attribute-anchored visual-semantic space during training. At test time, we introduce Relational Semantic Grounding (RSG), which grounds unknown samples with similar and dissimilar known-class anchors, prompts the LLM to generate candidate concepts, and reranks them in the learned semantic space. The selected concept is further used for confidence-guided test-time semantic stabilization. By coupling attribute-level semantic alignment with relational concept grounding, SEGA transforms anonymous test-time clusters into interpretable semantic concepts. Experiments show that SEGA improves TTD baselines with the promise of semantic grounding for open-world.
