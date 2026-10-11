---
title: "MetaOPD: Meta-Learned Token Weighting for On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11989"
tags: ["MetaOPD", "同策略蒸馏", "双层优化"]
---

# MetaOPD: Meta-Learned Token Weighting for On-Policy Distillation

MetaOPD用双层优化联合学习学生模型与token加权网络，0.6B与1.7B学生Pass@8分别提升5.97与6.41分。

[阅读原文](https://arxiv.org/abs/2610.11989)

## 内容

arXiv:2610.11989v1 Announce Type: new
Abstract: On-policy distillation (OPD) trains a student on its own generated responses using token-level teacher supervision. However, uniform weighting overlooks differences in token learning value, while existing weighting methods rely on predefined mappings from prediction signals to token weights. These mappings are not learned from the effectiveness of the resulting student updates, limiting their ability to adapt to evolving learning needs. In this paper, we propose MetaOPD, a bilevel optimization framework that jointly learns the student model and a lightweight token-weighting network. The inner objective updates the student through weighted OPD, while the outer objective optimizes the weighting network using validation loss on reference solutions after a virtual student update. Differentiating through this update connects weighting decisions to their effects on post-update performance, allowing the mapping from prediction signals to token weights to evolve alongside the student. Experiments on six mathematical reasoning and three out-of-domain datasets, covering two student scales and seven baselines, demonstrate the effectiveness of MetaOPD, with Avg@8/Pass@8 gains over OPD of 1.99/5.97 percentage points for the 0.6B student and 2.25/6.41 points for the 1.7B student.
