---
title: "CARE: Constrained Attention Refinement for Fine-Grained Visual Classification via Teacher-Student Distillation"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 73
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11153"
tags: ["CARE", "细粒度分类", "师生蒸馏"]
---

# CARE: Constrained Attention Refinement for Fine-Grained Visual Classification via Teacher-Student Distillation

提出CARE约束注意力精炼框架，通过DINOv2教师蒸馏与注意力多样性正则，CUB Top-1达78.5%。

[阅读原文](https://arxiv.org/abs/2610.11153)

## 内容

arXiv:2610.11153v1 Announce Type: cross
Abstract: Fine-grained visual classification requires models to recognize subtle local traits while exposing the visual evidence behind their predictions. Class-specific attention pathways provide a natural basis for interpretable recognition, but their constrained prediction structure limits discriminative capacity and underuses intermediate representations from strong pretrained backbones. To address this problem, we propose CARE, a constrained attention refinement framework for interpretable fine-grained recognition via teacher-student distillation. CARE keeps the final prediction and explanation within a class-specific attention student, while introducing a training-only auxiliary query teacher that reads selected intermediate DINOv2 layers with learnable queries. The teacher fuses multi-level representations and transfers logit-standardized class-discriminative knowledge to the student. To further refine the explanation pathway, we design diversity and sparsity terms to regularize student attention heads, reducing redundancy and encouraging compact trait localization. Experiments on CUB, Oxford-IIIT Pet, Stanford Dogs, and Stanford Cars show that CARE achieves strong classification performance under an interpretable frozen-backbone setting, reaching 78.5% Top-1 accuracy on CUB. Faithfulness analysis with insertion and deletion metrics further indicates that the top-ranked attention regions retain class-relevant evidence for explanation.
