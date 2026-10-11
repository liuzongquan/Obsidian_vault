---
title: "Elucidating the Space of Enzymatic Reaction: A Unified Benchmark and Pretrained Model"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 76
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11694"
tags: ["VenusRX", "酶反应", "EC预测"]
---

# Elucidating the Space of Enzymatic Reaction: A Unified Benchmark and Pretrained Model

发布酶反应统一基准VenusRX-Bench与T5式模型VenusRX，覆盖正向预测、单步逆合成与EC号预测。

[阅读原文](https://arxiv.org/abs/2610.11694)

## 内容

arXiv:2610.11694v1 Announce Type: cross
Abstract: Existing reaction models primarily learn molecular transformations, whereas enzy- matic reactions depend jointly on molecular structure and catalytic function. We formulate this problem as learning an enzymatic reaction space linking reactants, products, and Enzyme Commission (EC) annotations. To characterize this space, we introduce VenusRX-Bench, a unified benchmark for forward reaction prediction, single-step retrosynthesis, and EC-number prediction. VenusRX-Bench integrates reactions from multiple biochemical databases with standardized curation, leakage- controlled splits, and consistent evaluation. Benchmarking representative chemical and enzymatic models reveals a clear chemical-to-enzymatic domain gap, driven by limited domain data, catalytic-context dependency, and the difficulty of modeling large biomolecular structures. To bridge this gap, we develop VenusRX, a unified T5-style sequence-to-sequence model for enzymatic reactions. VenusRX jointly learns forward prediction, ret- rosynthesis, and reaction reconstruction, with two-stage training on millions of template-expanded reactions followed by real biochemical reactions. In addition, optional EC conditioning incorporates catalytic context, while Molecule Library- Constrained Decoding improves the generation of complex biomolecules. Across benchmark tasks and challenging generalization splits, VenusRX achieves the best or competitive performance on most evaluated settings over representative chem- ical and enzymatic baselines. Moreover, EC information consistently improves reaction prediction, while learned reaction representations support accurate EC prediction, revealing a bidirectional relationship between reaction structure and catalytic function. Together, VenusRX-Bench and VenusRX provide a unified framework for elucidating and modeling enzymatic reaction space
