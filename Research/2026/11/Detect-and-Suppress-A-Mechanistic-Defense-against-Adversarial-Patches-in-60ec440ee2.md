---
title: "Detect and Suppress: A Mechanistic Defense against Adversarial Patches in VLA Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.03498"
tags: ["VLA", "对抗补丁", "稀疏自编码器"]
---

# Detect and Suppress: A Mechanistic Defense against Adversarial Patches in VLA Models

用稀疏自编码器定位与对抗补丁相关的VLA特征，仅在探针检测到攻击时抑制该特征，提升LIBERO-10成功率且免微调。

[阅读原文](https://arxiv.org/abs/2610.03498)

## 内容

arXiv:2610.03498v2 Announce Type: replace-cross
Abstract: Adversarial patches can disrupt Vision-Language-Action (VLA) models by manipulating visual observations, leading to failures in robot control. However, it remains poorly understood which internal mechanisms underlie these failures and how targeted interventions can mitigate them. In this work, we mechanistically analyze VLA representations using a sparse autoencoder (SAE) and identify a feature whose activation strongly correlates with the presence of an adversarial patch. Based on this analysis, we suppress the identified feature at inference time only when a linear probe detects an attack. This intervention improves robustness without the cost of fine-tuning the VLA. We evaluate our method against VLA adversarial patch attacks on LIBERO-10. Conditional intervention improves success rate under intermittent attacks, whereas continuously applying the same intervention substantially degrades policy performance. These results show that attack-related internal representations can provide useful targets for VLA adversarial defense and that controlling when to intervene is important for limiting disruption to nominal policy behavior.
