---
title: "Efficient Hybrid Distillation: Synergizing Score and Adversarial Objectives for One-Step Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03017"
tags: ["EASD", "一步扩散", "分数蒸馏"]
---

# Efficient Hybrid Distillation: Synergizing Score and Adversarial Objectives for One-Step Diffusion

发现分数与对抗蒸馏有效噪声区间互补，提出区间自适应混合蒸馏，一步生成FID达1.39。

[阅读原文](https://arxiv.org/abs/2611.03017)

## 内容

arXiv:2611.03017v1 Announce Type: new
Abstract: Numerous distillation methods have been developed to accelerate diffusion models. Recent research indicates that hybrid strategies---blending different paradigms---yield superior results compared to single-method approaches. However, current works predominantly rely on a simple combination of objectives, leaving the question of how to effectively synergize them largely underexplored. In this paper, we specifically investigate the synergy between Score Distillation and Adversarial Distillation. We reveal that their operating zones are distinct and complementary: Score Distillation is effective in high-noise regimes for capturing the global distribution yet lacks fine-grained supervision in low-noise regions. Conversely, Adversarial Distillation is effective in low-noise regions but is prone to instability and suffers from discriminator failure when applied to high-noise intervals. Leveraging this insight, we propose Efficient Adversarial Score Distillation (EASD), a framework that synergizes these objectives via a regime-adaptive sampling strategy, directing each objective to focus on its effective interval. We further apply this paradigm to DiT-based Flow Matching models. Empirically, our method achieves a promising one-step FID of 1.39 on ImageNet 256$\times$256 using the SiT-XL/2+REPA model. This work provides a concrete guideline for maximizing the potential of hybrid distillation. Our code and model are available at https://github.com/pf0607/EASD .
