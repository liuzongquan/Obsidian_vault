---
title: "Benchmarking Compositional Generalisation for Machine Learning Interatomic Potentials"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.08988"
tags: ["机器学习势", "组合泛化", "分子基准"]
---

# Benchmarking Compositional Generalisation for Machine Learning Interatomic Potentials

提出四个组合泛化任务评测机器学习原子间势，最先进模型在分布外误差常高出一个数量级。

[阅读原文](https://arxiv.org/abs/2605.08988)

## 内容

arXiv:2605.08988v2 Announce Type: replace-cross
Abstract: Machine Learning Interatomic Potentials play a fundamental role in computational chemistry and materials science, enabling applications from molecular dynamics simulations to drug design and materials discovery. While recent approaches can estimate inter-atomic forces with high precision, it remains unclear to what extent they can generalise to previously unseen molecules. Do they learn the compositional structure of chemistry, capturing how molecular fragments and their combinations determine properties, or do they primarily learn to interpolate patterns that are specific to the training examples? To address this question, we propose a benchmark consisting of four tasks that require some form of compositional generalisation. In each task, models are tested on molecules that were unseen during training, but the training data is chosen such that generalisation to the test examples should be feasible for models that learn the underlying physical principles. Our empirical analysis shows that the considered tasks are highly challenging for state-of-the-art models, with errors on out-of-distribution examples often an order of magnitude higher than on in-distribution examples, even when using foundation models that have been pre-trained on millions of molecules.
