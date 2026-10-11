---
title: "VLA Grounder: Language-Conditioning Space Optimization for Black-Box VLA Models"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 83
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.04517"
tags: ["VLA Grounder", "语言条件", "黑盒VLA"]
---

# VLA Grounder: Language-Conditioning Space Optimization for Black-Box VLA Models

提出VLA Grounder，优化语言条件空间而非动作权重，提升黑盒VLA在指令敏感任务成功率。

[阅读原文](https://arxiv.org/abs/2607.04517)

## 内容

arXiv:2607.04517v2 Announce Type: replace
Abstract: Vision-Language-Action (VLA) models are commonly treated as end-to-end action policies conditioned on natural-language task descriptions. In practice, however, their behavior often depends sharply on how the instruction is phrased, suggesting that language is not merely a task label but an optimizable conditioning input. We study whether frozen VLA policies can be improved by optimizing language space rather than updating action weights. Our method introduces a language-conditioning space policy that translates a human instruction into a short VLA-grounded command using object appearance, spatial relations, and target-grounding cues. The language-conditioning space policy is optimized with reinforcement learning from sparse task-completion rewards, while the downstream VLA remains fully frozen. Experiments on RL4VLA and VL-Think show that language-conditioning space optimization improves success on instruction-sensitive, symbolic, and multi-object manipulation tasks, demonstrating that language can serve as an optimizable variable for robot foundation models.
Website: https://cognitiveaisystems.github.io/VLA-Grounder/
