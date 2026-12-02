---
title: "Interpretable Remote Sensing Image Classification with Limited Labels Based on Active Learning of Deep Belief Rules"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00803"
tags: ["PDBR", "主动学习", "遥感分类"]
---

# Interpretable Remote Sensing Image Classification with Limited Labels Based on Active Learning of Deep Belief Rules

提出PDBR与DRAL框架，用可解释规则和主动学习减少遥感标注需求。

[阅读原文](https://arxiv.org/abs/2612.00803)

## 内容

arXiv:2612.00803v1 Announce Type: cross
Abstract: Remote sensing image classification is the core of intelligent interpretation of remote sensing images, and trustworthy decisions are critical to many safe-critical applications. Currently, this field faces two major challenges in trustworthiness guarantee: first, the black-box nature of deep learning models leads to poor interpretability of classification decisions, which impairs the trustworthiness of the results; second, the contradiction between the models' reliance on large-scale labeled samples and the high cost of annotation causes a decline in model reliability when labeled data is scarce, thus triggering doubts about the trustworthiness of classification decisions. To address the above problems, this paper proposes a framework based on Prototype-based Deep Belief Rules (PDBR) and Deep Reinforcement-based Active Learning (DRAL) to construct a more interpretable remote sensing image classification model with limited labels. This method first leverages the prototype-based deep belief rules to construct an interpretable process for remote sensing image classification. Second, it adaptively searches for the optimal sample selection policy based on DRAL by introducing the group relative policy optimization mechanism; meanwhile, it takes PDBR-based interpretable classifier to design smoother and denser reward signals, and relies on group relative rewards to achieve stable policy update and efficient policy search. Finally, it builds a cyclic iterative framework of the sample selector and the interpretable classification model, which ensures the classification performance while reducing the cost and demand for expert annotation. Experimental results show that this method significantly reduces the number of labeled samples while maintaining high classification accuracy and interpretability.
