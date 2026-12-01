---
title: "Positive, Negative, or Unmentioned: Constrained 3D CT Report Generation via Masked Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38834"
tags: ["ConDiff", "CT报告生成", "掩码扩散"]
---

# Positive, Negative, or Unmentioned: Constrained 3D CT Report Generation via Masked Diffusion

提出ConDiff约束掩码扩散模型生成3D CT报告，引入未提及状态并减少假阴性。

[阅读原文](https://arxiv.org/abs/2611.38834)

## 内容

arXiv:2611.38834v1 Announce Type: new
Abstract: CT reports state each observation as present or absent, or leave it unmentioned. Radiologists report present findings but state an absent observation only when its absence answers the clinical question; in automatic generation, this choice of what to state becomes a constraint on each observation. However, existing constraints for CT report generation are at most binary, with no unmentioned state, which leads to false negations of present findings. They are also coarse, acting on a whole report or section, which leads to missed positive findings. Masked diffusion language models (MDLMs) fill a canvas of masked tokens in any order, so a constraint can be placed where its statement is written. We present ConDiff, Constrained Masked Diffusion, to our knowledge the first MDLM for 3D CT report generation, with one canvas segment per constrained observation. Three-State Constraint Planning adds the unmentioned state and plans a negative statement only when it is worth the risk of a false negation. Since a reference sentence can state multiple observations, Latent Sentence Assignment learns which of its segments writes it. Position-Constrained Canvas Diffusion places each constraint within its segment, so each statement is generated under its own constraint. On RadGenome-ChestCT and CTRG-Chest, ConDiff is state-of-the-art on almost all language, clinical, and polarity metrics, with the fewest false negations and the highest positive-finding F1. Given the same constraints as a text prompt, an autoregressive model scores significantly lower than ConDiff on GREEN and RaTEScore. Code will be publicly released.
