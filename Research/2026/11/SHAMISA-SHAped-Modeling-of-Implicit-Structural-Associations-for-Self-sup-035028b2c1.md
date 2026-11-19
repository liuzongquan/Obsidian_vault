---
title: "SHAMISA: SHAped Modeling of Implicit Structural Associations for Self-supervised No-Reference Image Quality Assessment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.13669"
tags: ["SHAMISA", "无参考图像质量", "自监督"]
---

# SHAMISA: SHAped Modeling of Implicit Structural Associations for Self-supervised No-Reference Image Quality Assessment

提出SHAMISA非对比自监督框架，用组合失真引擎构造结构化关系监督，免主观分标注训练无参考图像质量评估。

[阅读原文](https://arxiv.org/abs/2603.13669)

## 内容

arXiv:2603.13669v3 Announce Type: replace-cross
Abstract: No-Reference Image Quality Assessment (NR-IQA) aims to estimate perceptual quality without access to a pristine reference. Learning an NR-IQA model faces a fundamental bottleneck because it requires many costly human perceptual labels. We propose SHAMISA, a non-contrastive self-supervised framework that learns from unlabeled distorted images through explicitly structured relational supervision. Unlike prior methods that impose rigid binary similarity constraints, SHAMISA shapes soft, controllable implicit structural associations that are both distortion-aware and content-sensitive. A key innovation is its compositional distortion engine, which generates an uncountable family of degradations from continuous parameter spaces and groups the resulting images so that exactly one distortion factor varies at a time. This construction enables fine-grained control over representational similarity during training. Images with shared distortion patterns are pulled together in the embedding space, while severity variations produce structured shifts. Dual-source relation graphs integrate known degradation profiles with emergent structural affinities throughout pre-training. The learned encoder is then frozen and paired with a linear regressor. Extensive experiments on synthetic, authentic, and cross-dataset NR-IQA benchmarks demonstrate strong overall performance, improved transfer in the reported cross-dataset comparisons, and favorable qualitative robustness diagnostics. Self-supervised pre-training requires no IQA opinion-score annotations or contrastive loss.
