---
title: "UACR: Uncertainty-Aware Collaborative Routing for Explainable Industrial Anomaly Inspection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28655"
tags: ["UACR", "工业异常检测", "不确定性路由"]
---

# UACR: Uncertainty-Aware Collaborative Routing for Explainable Industrial Anomaly Inspection

提出不确定性感知协同路由，按样本分配计算，准确率提升5.16%且延迟降31.5%。

[阅读原文](https://arxiv.org/abs/2611.28655)

## 内容

arXiv:2611.28655v1 Announce Type: new
Abstract: Industrial anomaly inspection requires not only accurate anomaly discrimination but also trustworthy explanations for operators, while satisfying the strict latency constraints of online inspection. Existing methods, however, typically apply a fixed computational path to all samples, making it difficult to strike a good balance among detection accuracy, inference efficiency, and interpretability. To address this issue, we propose UACR, an uncertainty-aware collaborative routing framework for explainable industrial anomaly inspection. UACR aims to deliver reliable anomaly decisions together with operator-facing explanations under the online inspection budget, while adaptively allocating computation so that ambiguous cases receive deeper scrutiny. The framework consists of two stages. Stage I, Offline Training and Routing Hyperparameter Search, learns the anomaly inspection modules and calibrates the uncertainty estimator that drives routing. Stage II, Uncertainty-Aware Adaptive Routing, collaboratively dispatches each input across inspection paths according to its estimated uncertainty. Experimental results on multiple public datasets show that UACR achieves over 5.16% improvement in accuracy compared to the baseline method, while reducing latency by over 31.5%. It also enhances the interpretability of industrial detection by over 15%.
