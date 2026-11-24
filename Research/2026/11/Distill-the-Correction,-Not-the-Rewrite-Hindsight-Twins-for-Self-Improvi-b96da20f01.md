---
title: "Distill the Correction, Not the Rewrite: Hindsight Twins for Self-Improving Text-to-Image Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31048"
tags: ["HinT", "文生图对齐", "自蒸馏"]
---

# Distill the Correction, Not the Rewrite: Hindsight Twins for Self-Improving Text-to-Image Models

提出Hindsight Twins只蒸馏修正而非重写，在多个文生图模型上保持低偏差并持续提升对齐。

[阅读原文](https://arxiv.org/abs/2611.31048)

## 内容

arXiv:2611.31048v1 Announce Type: new
Abstract: Text-to-image models can learn from their own mistakes by distilling a self-teacher conditioned on a vision-language critic's revised prompt. However, such self-teachers barely improve alignment, and both they and their hindsight-contrast variants absorb the critic's unintended additions to the scene, such as lighting or scenery. We attribute this to two factors: (1) the prompt already specifies the desired fix, so a useful revision must go beyond the failed span, often rewriting the entire scene and adding details that overshadow the fix; (2) although the critic localizes the error to a single span, self-teachers condition on the rewrite, entangling the intended fix with unintended additions. Motivated by these insights, we propose Hindsight Twins (HinT), which fills the critic's revision template once with the intended fix and once with the observed error and distills only their velocity difference, anchored at the user's prompt. Because text encoders spread the edit of a single slot to all other tokens, HinT further aligns the twins' token states outside the slot. Across Qwen-Image-2512, SD3.5-M, and FLUX.2-klein, HinT keeps the rate of critic-induced bias at the base-model level while matching or exceeding the alignment gains of prior self-distillation, and it keeps improving over twelve rounds of self-training where contrastive baselines decay.
