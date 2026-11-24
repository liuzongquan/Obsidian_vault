---
title: "Planning in 8 Tokens: A Compact Discrete Tokenizer for Latent World Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.05438"
tags: ["CompACT", "离散Tokenizer", "世界模型"]
---

# Planning in 8 Tokens: A Compact Discrete Tokenizer for Latent World Model

提出CompACT离散tokenizer，将单帧观测压缩至8个token，使世界模型规划速度提升数个数量级。

[阅读原文](https://arxiv.org/abs/2603.05438)

## 内容

arXiv:2603.05438v2 Announce Type: replace-cross
Abstract: World models provide a powerful framework for simulating environment dynamics conditioned on actions or instructions, enabling downstream tasks such as action planning or policy learning. Recent approaches leverage world models as learned simulators, but its application to decision-time planning remains computationally prohibitive for real-time control. A key bottleneck lies in latent representations: conventional tokenizers encode each observation into hundreds of tokens, making planning both slow and resource-intensive. To address this, we propose CompACT, a discrete tokenizer that compresses each observation into as few as 8 tokens, drastically reducing computational cost while preserving essential information for planning. An action-conditioned world model that occupies CompACT tokenizer achieves competitive planning performance with orders-of-magnitude faster planning, offering a practical step toward real-world deployment of world models.
