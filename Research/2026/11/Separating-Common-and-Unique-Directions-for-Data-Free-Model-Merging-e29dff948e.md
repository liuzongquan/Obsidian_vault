---
title: "Separating Common and Unique Directions for Data-Free Model Merging"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04108"
tags: ["CUSD", "模型合并", "子空间分解"]
---

# Separating Common and Unique Directions for Data-Free Model Merging

提出无数据模型合并预处理方法CUSD，分离任务向量的公共与独有方向，44个模型与算子组合中42个改善，最高提升22.5%。

[阅读原文](https://arxiv.org/abs/2611.04108)

## 内容

arXiv:2611.04108v1 Announce Type: cross
Abstract: Model merging combines multiple fine-tuned models without additional training, and arithmetic methods have emerged as a simple yet effective way to merge models without data. However, existing arithmetic methods treat task vectors in parameter space and apply a single element-wise rule to directions that can differ in mergeability. In a shared directional basis, we find a consistent two-regime structure: a low-dispersion common bulk shared across tasks and a high-dispersion task-dominated tail that carries disproportionate energy. These findings motivate Common--Unique Subspace Decomposition (CUSD), a data-free pre-merging method that separates task vectors into common and unique directional components, merges the common components with downstream arithmetic operator, and retains unique residuals separately. Experiments across $11$ base models, four model families, and four arithmetic-based merging operators show that CUSD improves 42 of 44 model--operator combinations and achieves up to 22.5% improvement over the corresponding baselines. Our code is publicly available at https://github.com/stwang666/CUSD
