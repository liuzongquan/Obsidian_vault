---
title: "Dr.EMO: De-biased Reward Optimization for Emotionally Expressive Text-to-Speech"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01849"
tags: ["情感TTS", "奖励优化", "Dr.EMO"]
---

# Dr.EMO: De-biased Reward Optimization for Emotionally Expressive Text-to-Speech

提出去偏情感奖励模型与Dr.EMO后训练框架，超90%合成语音呈现清晰情感表达。

[阅读原文](https://arxiv.org/abs/2612.01849)

## 内容

arXiv:2612.01849v1 Announce Type: new
Abstract: Achieving natural and controllable emotional expression remains a key challenge in text-to-speech (TTS) synthesis. Reinforcement learning offers a promising approach through emotion reward optimization. However, such optimization relies on reward models that can reliably recognize emotions in synthesized speech. Since human-verified emotional labels for synthesized speech are scarce, existing methods typically employ speech emotion recognition (SER) models trained on real human speech as reward models. Yet, we identify a substantial misalignment between such models and human judgments on synthesized speech. To address this issue, we curate an open-source dataset of manually filtered synthesized speech with clear emotional expression and train a de-biased emotion reward model that better aligns with human judgments. Based on this model, we introduce Dr.EMO, a post-training framework that integrates human-aligned emotion reward modeling with multi-objective group relative policy optimization to enhance emotional expressiveness while preserving general TTS capabilities. Experiments demonstrate that Dr.EMO achieves state-of-the-art emotional expressiveness among the evaluated systems, with over 90% of synthesized utterances exhibiting clear emotional expression. Our findings highlight the importance of reliable, de-biased rewards for effective emotional TTS training.
