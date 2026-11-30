---
title: "Diversity-Aware Reverse Kullback-Leibler Divergence for Large Language Model Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.00223"
tags: ["DRKL", "知识蒸馏", "KL散度"]
---

# Diversity-Aware Reverse Kullback-Leibler Divergence for Large Language Model Distillation

分析反向KL导致学生过度自信，提出多样性感知DRKL改善保真度与多样性权衡。

[阅读原文](https://arxiv.org/abs/2604.00223)

## 内容

arXiv:2604.00223v2 Announce Type: replace-cross
Abstract: Reverse Kullback-Leibler (RKL) divergence has recently emerged as the preferred objective for large language model (LLM) distillation, consistently outperforming forward KL (FKL), particularly under large vocabularies and significant teacher-student capacity mismatch, where RKL focuses learning on dominant modes rather than enforcing dense alignment. However, RKL introduces a structural limitation that drives the student toward overconfident predictions. We first analyze RKL by decomposing its gradients into target and non-target components, and show that non-target gradients consistently push the target logit upward even when the student already matches the teacher, thereby reducing output diversity. Also, RKL provides weak supervision over non-target classes, leading to poor tail alignment. We thus propose diversity-aware RKL (DRKL), which removes this gradient effect and strengthens non-target supervision while retaining the optimization benefits of RKL. Experiments across datasets and model families show that DRKL consistently outperforms FKL, RKL, and other strong distillation objectives, achieving a superior fidelity-diversity trade-off. Our code is available at https://github.com/lhchau/drkl-diversity-aware-kl.
