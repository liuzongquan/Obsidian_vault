---
title: "TrimData: Transfer-Aware Multimodal Data Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00496"
tags: ["TrimData", "多模态数据筛选", "LLaVA"]
---

# TrimData: Transfer-Aware Multimodal Data Selection

提出TrimData，按数据集配比与图像贡献双重选取数据，10%预算下11个基准均超随机选取。

[阅读原文](https://arxiv.org/abs/2612.00496)

## 内容

arXiv:2612.00496v1 Announce Type: new
Abstract: Vision-language models learn from a large pool of image-text pairs drawn from several datasets. By keeping examples that help the model learn, data selection aims for the largest performance gain at a fixed training cost or comparable performance with less computation. The two decisions are how much data to take from each dataset and which examples to keep. The benefit of adding a dataset depends on what the model can already learn from the training data. The challenge is to choose dataset proportions based on how the mixture affects learning, while choosing individual examples based on how much their images help predict the answer. We introduce TrimData, which uses different measurements for the two decisions. It first runs short training experiments, varying how much of the training set comes from each dataset to estimate the effect on loss for examples held out from training. These estimates guide how much data to take from each dataset, aiming to lower predicted loss on the target dataset while limiting any predicted increase on each of the other training datasets. To choose training examples, TrimData measures how the loss on the reference answer changes when the image's visual content is removed. Our method removes the examples for which the image helps least, then samples from those that remain to fill each dataset's count. We evaluate TrimData at selection budgets from 5% to 20% with LLaVA-1.5-7B and LLaVA-1.5-13B. Our method outperforms published baselines at multiple budgets and with both model sizes. At the 10% budget with the 7B model, TrimData outperforms random selection on all eleven benchmarks, with relative gains from 1.91% to 19.86%, and beats all tested data selection baselines on seven of the eleven, with relative gains from 0.38% to 11.63%.
