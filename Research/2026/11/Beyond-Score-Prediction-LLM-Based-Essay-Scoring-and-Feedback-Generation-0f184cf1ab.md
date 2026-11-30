---
title: "Beyond Score Prediction: LLM-Based Essay Scoring and Feedback Generation via Reinforcement Learning with Rubric Rewards"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.19219"
tags: ["RLAES", "作文评分", "反馈生成"]
---

# Beyond Score Prediction: LLM-Based Essay Scoring and Feedback Generation via Reinforcement Learning with Rubric Rewards

提出RLAES用评分标准奖励强化学习联合优化作文评分与反馈，ASAP上QWK达0.803。

[阅读原文](https://arxiv.org/abs/2607.19219)

## 内容

arXiv:2607.19219v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) have been widely applied to automated essay scoring (AES) and automated feedback generation (AFG). However, existing studies rely primarily on prompt engineering or supervised fine-tuning, while systematic research on reinforcement learning (RL) post-training and automated evaluation of feedback quality remains limited. We propose RLAES, a unified LLM framework that jointly optimizes essay scoring and feedback generation through RL. To make feedback quality measurable, interpretable, and usable for training, we introduce Rubric-based Feedback Evaluation (RFE), an essay-grounded feedback evaluation framework comprising 166 fine-grained binary rubric items and an LLM-as-judge. Building on RFE, we propose Adaptive Gated Feedback Optimization (AGFO), which activates rubric-based feedback rewards on demand during RL, reducing evaluation overhead while improving feedback quality. We also propose Adjacent Contrastive Reasoning (ACR) to improve ordinal score calibration by explicitly contrasting adjacent score levels. Experimental results show that RFE rankings closely align with expert preferences. On the ASAP benchmark, RLAES achieves the best scoring performance among LLM-based methods (QWK = 0.803), while human pairwise evaluation favors its feedback over both the initialization and score-only RL. Code and RFE resources are available at https://github.com/hellomuyi/RLAES.
