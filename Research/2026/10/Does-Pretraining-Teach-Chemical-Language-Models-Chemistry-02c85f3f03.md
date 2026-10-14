---
title: "Does Pretraining Teach Chemical Language Models Chemistry?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18651"
tags: ["化学语言模型", "预训练", "分子性质预测"]
---

# Does Pretraining Teach Chemical Language Models Chemistry?

在64个分子性质数据集上发现化学语言模型预训练收益不随规模增长且低于GBDT。

[阅读原文](https://arxiv.org/abs/2610.18651)

## 内容

arXiv:2610.18651v1 Announce Type: cross
Abstract: Chemical language models (CLMs) are pretrained on large corpora of molecules with the aim of learning representations that transfer to diverse downstream tasks. Here, we systematically study the effects of pretraining using a series of such CLMs across 64 molecular property prediction datasets. We find that the downstream gains of pretraining in CLMs do not scale and performance saturates below gradient-boosting baselines. Across the regimes evaluated, only supervised pretraining on traditional physico-chemical descriptors consistently improves downstream performance for the CLMs tested whereas some forms of pretraining result in models worse than a randomly initialized encoder. While models can resolve molecular structure well, they do so no better than a randomly initialized model, suggesting that, at best, CLMs learn descriptor-like properties in addition to low-level token statistics during pretraining, but surprisingly little chemistry beyond what classical molecular features already capture.
