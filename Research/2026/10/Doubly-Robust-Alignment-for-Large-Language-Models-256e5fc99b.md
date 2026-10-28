---
title: "Doubly Robust Alignment for Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2506.01183"
tags: ["DRPO", "RLHF", "双稳健"]
---

# Doubly Robust Alignment for Large Language Models

提出双稳健偏好优化算法，在偏好模型或参考策略之一正确设定时仍保持一致性。

[阅读原文](https://arxiv.org/abs/2506.01183)

## 内容

arXiv:2506.01183v3 Announce Type: replace-cross
Abstract: This paper studies reinforcement learning from human feedback (RLHF) for aligning large language models with human preferences. While RLHF has demonstrated promising results, many algorithms are highly sensitive to misspecifications in the underlying preference model (e.g., the Bradley-Terry model), the reference policy, or the reward function, resulting in undesirable fine-tuning. To address model misspecification, we propose a doubly robust preference optimization algorithm that remains consistent when either the preference model or the reference policy is correctly specified (without requiring both). Our proposal demonstrates superior and more robust performance than state-of-the-art algorithms, both in theory and in practice. The code is available at https://github.com/DRPO4LLM/DRPO4LLM
