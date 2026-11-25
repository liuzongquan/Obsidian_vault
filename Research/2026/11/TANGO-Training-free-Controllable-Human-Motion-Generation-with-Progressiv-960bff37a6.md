---
title: "TANGO: Training-free Controllable Human Motion Generation with Progressive Token Guidance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14935"
tags: ["TANGO", "动作生成", "免训练控制"]
---

# TANGO: Training-free Controllable Human Motion Generation with Progressive Token Guidance

提出TANGO，用多尺度离散动作token的渐进引导实现免训练可控人体动作生成。

[阅读原文](https://arxiv.org/abs/2605.14935)

## 内容

arXiv:2605.14935v2 Announce Type: replace
Abstract: We present TANGO, a progressive token guidance framework for training-free controllable human motion generation. Unlike control approaches that primarily operate at a fixed temporal resolution, TANGO leverages a multi-scale hierarchy of discrete motion tokens to establish a structured control process, progressively guiding global motion structure before refining local details. At each scale, the differentiable control objective guides all current-scale token distributions, and the sampled tokens condition subsequent finer-scale predictions. To address the challenge of discrete categorical sampling, we adopt a first-order approach following the Bayesian principle, adjusting token sampling distributions with a single first-order update per scale. To further improve guidance consistency, we introduce Within-Scale Interdependency (WSI) guidance to account for how token choices jointly affect the control objective, and Cross-Scale Consistency (CSC) guidance to estimate how remaining finer scales may affect the final control outcome. Together, these complementary guidance mechanisms enable consistent and effective progressive control without additional control-specific training. Experiments demonstrate the effectiveness of TANGO across different control objectives in terms of motion quality, control accuracy, and generalization to unseen constraints.
