---
title: "Reorienting Adversarial Optimization for Transferable Vision-Language Attacks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38007"
tags: ["RAO", "对抗迁移性", "视觉语言预训练"]
---

# Reorienting Adversarial Optimization for Transferable Vision-Language Attacks

提出RAO对抗优化框架，通过历史轨迹多样化搜索与全局局部语义联合评估提升视觉语言攻击迁移性。

[阅读原文](https://arxiv.org/abs/2611.38007)

## 内容

arXiv:2611.38007v1 Announce Type: new
Abstract: Adversarial attacks are crucial for evaluating the robustness of vision-language pre-trained (VLP) models. However, existing attacks often suffer from limited transferability across unseen models, restricting their effectiveness in assessing cross-model robustness. A key limitation is insufficient exploration of the adversarial search space, which may lead to overfitting to surrogate models and poor generalization to unseen models. To address this limitation, we propose Reorienting Adversarial Optimization (RAO), a unified framework that enhances attack transferability through diversified adversarial search across visual and textual modalities. For image attacks, RAO exploits historical optimization trajectories to broaden the directional search space and explore diverse optimization directions, enabling the optimization process to escape potentially suboptimal trajectories. For text attacks, RAO comprehensively explores candidate word substitutions and jointly evaluates their effectiveness in disrupting global and local cross-modal semantic alignment. By reorienting adversarial optimization beyond locally preferred updates, RAO mitigates reliance on surrogate-specific optimization patterns and promotes more transferable perturbations across modalities. Extensive experiments across diverse benchmarks, VLP models, and downstream tasks, supported by theoretical analysis, demonstrate that RAO achieves superior attack transferability compared with state-of-the-art methods. The code is released at https://github.com/RAO-Attack/RAO.
