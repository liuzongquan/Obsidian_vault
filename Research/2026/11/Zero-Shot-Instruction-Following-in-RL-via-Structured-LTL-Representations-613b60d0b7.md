---
title: "Zero-Shot Instruction Following in RL via Structured LTL Representations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.14344"
tags: ["LTL", "零样本指令", "多任务RL"]
---

# Zero-Shot Instruction Following in RL via Structured LTL Representations

用有限自动机生成的布尔公式序列条件化策略，结合分层网络与注意力实现零样本LTL指令跟随。

[阅读原文](https://arxiv.org/abs/2602.14344)

## 内容

arXiv:2602.14344v3 Announce Type: replace-cross
Abstract: We study instruction following in multi-task reinforcement learning, where an agent must zero-shot execute novel tasks not seen during training. In this setting, linear temporal logic (LTL) has recently been adopted as a powerful framework for specifying structured, temporally extended tasks. While existing approaches successfully train generalist policies, they often struggle to effectively capture the rich logical and temporal structure inherent in LTL specifications. In this work, we address these concerns with a novel approach to learn structured task representations that facilitate training and generalisation. Our method conditions the policy on sequences of Boolean formulae constructed from a finite automaton of the task. We propose a hierarchical neural architecture to encode the logical structure of these formulae, and introduce an attention mechanism that enables the policy to reason about future subgoals. Experiments in a variety of complex environments demonstrate the strong generalisation capabilities and superior performance of our approach.
