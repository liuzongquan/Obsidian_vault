---
title: "Toward Cognitive Supersensing in Multimodal Large Language Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.01541"
tags: ["认知超级感知", "LVIP", "多模态推理"]
---

# Toward Cognitive Supersensing in Multimodal Large Language Model

提出Cognitive Supersensing训练范式，加入潜视觉意象预测头与强化学习，并发布CogSense-Bench。

[阅读原文](https://arxiv.org/abs/2602.01541)

## 内容

arXiv:2602.01541v2 Announce Type: replace-cross
Abstract: Multimodal Large Language Models (MLLMs) have made rapid progress in open-vocabulary visual understanding, yet they often struggle with cognitive visual reasoning tasks that require maintaining, transforming, and simulating abstract visual states. Existing approaches primarily scale Chain-of-Thought (CoT) reasoning in language, forcing inherently spatial or visual computations into discrete text tokens. We introduce Cognitive Supersensing, a training paradigm that equips MLLMs with latent visual reasoning by integrating a Latent Visual Imagery Prediction (LVIP) head that progressively learns refined visual latent states aligned with the evolving reasoning context and target answer, thereby providing a structured visual grounding signal for internal reasoning. We further introduce a reinforcement learning stage that optimizes rationale trajectories using both answer evidence and LVIP-based latent grounding, encouraging reasoning paths that remain visually consistent. To evaluate the cognitive capabilities of MLLMs, we present CogSense-Bench, a comprehensive visual question answering (VQA) benchmark assessing five cognitive dimensions. Extensive experiments demonstrate that MLLMs trained with Cognitive Supersensing significantly outperform state-of-the-art baselines on CogSense-Bench and exhibit superior generalization on out-of-domain mathematics and science VQA benchmarks, suggesting that internal visual imagery may be key to bridging the gap between perceptual recognition and cognitive understanding. Causal analyses through noise injection, latent patching, and linear probing show that LVIP states progressively encode task-relevant visual structure and influence downstream answer probabilities, supporting their role as active reasoning signals.
