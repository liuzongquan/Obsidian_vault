---
title: "J-Anchor: Defending Against Prefill Attacks via J-Space Selective Refusal Restoration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01342"
tags: ["J-Anchor", "prefill越狱", "拒绝恢复"]
---

# J-Anchor: Defending Against Prefill Attacks via J-Space Selective Refusal Restoration

发现prefill过程中的拒绝信号侵蚀现象，提出免训练推理期防御J-Anchor选择性恢复拒绝信号。

[阅读原文](https://arxiv.org/abs/2611.01342)

## 内容

arXiv:2611.01342v2 Announce Type: replace-cross
Abstract: Prefill jailbreaks can cause safety-aligned language models to continue an unsafe assistant prefix even when they would refuse the same request under normal decoding. We study how the model's internal harmfulness and refusal signals evolve along this attacker-controlled trajectory. Using the Jacobian lens, we track vocabulary-grounded harmfulness and refusal signals from the assistant header through prefilling and subsequent generation. We identify a characteristic phenomenon, which we call refusal-state erosion: both the refusal signal and the harmfulness signal weaken as the prefill progresses, but the refusal signal progressively declines to the benign baseline by the end of the prefill, while the harmfulness signal remains above its benign baseline and detectable during subsequent generation. Motivated by this observation, we introduce J-Anchor, a training-free inference-time defense that uses the model's pre-attack harmfulness and refusal signals as a request-specific anchor and selectively restores weakened refusal in J-space during prefilling and decoding. J-Anchor substantially reduces attack success under both fixed and deep prefill attacks across different model families. J-Anchor largely preserves benign behavior and reasoning ability, and ablations highlight the importance of targeted restoration in the J-space refusal subspace. Our results suggest that preserving latent refusal dynamics offers a promising route to robust defense against prefill jailbreaks. Code is available at https://github.com/ubc-tea/J-Anchor.
