---
title: "When Do Composition Errors Change Decisions? Order Effects in Frozen Representations and World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38023"
tags: ["JEPA", "动作组合", "世界模型"]
---

# When Do Composition Errors Change Decisions? Order Effects in Frozen Representations and World Models

测量四个冻结视觉编码器与两个预训练世界模型中动作组合的顺序误差，并量化其对规划决策的损失。

[阅读原文](https://arxiv.org/abs/2611.38023)

## 内容

arXiv:2611.38023v1 Announce Type: cross
Abstract: Does an error in composing two learned actions change what an agent chooses? Planning with action-conditioned predictors in JEPA-style world models assumes that actions learned one at a time predict what happens when two of them are applied in either order. We measure how well this holds, and what it costs for decisions, in four frozen vision encoders (DINOv2, CLIP, SigLIP, MAE) and in two pretrained world models. On frozen encoders, composing affine maps fitted one action at a time on initial states predicts the order gap worse than a direct read-out of the initial representation in all 24 paired contrasts (fidelity margins 0.05 to 1.26). Training each map on initial and transformed states recovers much of this deficit and cuts the regret of a two-action choice by 0.40-0.57 for scale and translation; a shared non-linear operator adds fidelity, while the identity of the previous action adds almost nothing in the sequences studied. In Push-T, two pretrained world models from the JEPA-WMs release recover about half of the latent order gap. Their planners recognise which order produced a goal image even when the block ends in the same pose, yet, with goals and costs defined on the block pose alone, among the 221 of 300 fresh scenes meeting the pose-effect threshold, observing the true intermediate state reduced block-pose regret by about a quarter for both models (JEPA-WM 0.081 [0.042, 0.125], DINO-WM 0.065 [0.022, 0.114]). When the better order depends on an object's visible heading, choices track how linearly the heading can be read from each layer. Appendices report causal tests of weekday-shift operators in two language models and a test of operator transfer between encoders. Recognising a trajectory is not the same as predicting the consequence that matters for the goal.
