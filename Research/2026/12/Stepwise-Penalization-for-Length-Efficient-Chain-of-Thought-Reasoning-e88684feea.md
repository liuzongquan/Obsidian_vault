---
title: "Stepwise Penalization for Length-Efficient Chain-of-Thought Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.00296"
tags: ["SWAP", "思维链压缩", "步级惩罚"]
---

# Stepwise Penalization for Length-Efficient Chain-of-Thought Reasoning

按步重要性分配长度惩罚，平均缩短推理长度56.3%并提升准确率4.2%。

[阅读原文](https://arxiv.org/abs/2603.00296)

## 内容

arXiv:2603.00296v2 Announce Type: replace-cross
Abstract: Large reasoning models improve with more test-time computation, but often overthink, producing unnecessarily long chains-of-thought that raise cost without improving accuracy. Prior reinforcement learning approaches typically rely on a single outcome reward with trajectory-level length penalties, which cannot distinguish essential from redundant reasoning steps and therefore yield blunt compression. Although recent work incorporates step-level signals, such as offline pruning, supervised data construction, or verifier-based intermediate rewards, reasoning length is rarely treated as an explicit step-level optimization objective during RL. We propose Step-wise Adaptive Penalization (SWAP), a fine-grained framework that allocates length reduction across steps based on intrinsic contribution. We estimate step importance from the model's on-policy log-probability improvement toward the correct answer, then treat excess length as a penalty mass redistributed to penalize low-importance steps more heavily while preserving high-importance reasoning. We optimize with a unified outcome-process advantage within group-relative policy optimization. Extensive experiments demonstrate that SWAP reduces reasoning length by 56.3% on average while improving accuracy by 4.2% relative to the base model. Code and models are available at https://github.com/Kaylee0501/SwAP.
