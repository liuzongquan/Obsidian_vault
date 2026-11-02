---
title: "GRIT: Gradient Masking for Visually Misgrounded Tokens in Text-Rich Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41629"
tags: ["RLVR", "视觉接地", "文本密集推理"]
---

# GRIT: Gradient Masking for Visually Misgrounded Tokens in Text-Rich Reasoning

指出正确但视觉错配推理现象，提出GRIT对错配token做梯度掩码并发布GRIT-Bench，提升准确率与接地保真度。

[阅读原文](https://arxiv.org/abs/2610.41629)

## 内容

arXiv:2610.41629v1 Announce Type: cross
Abstract: Reinforcement learning with verifiable rewards (RLVR) has recently been extended to vision-language models (VLMs), yet its effectiveness remains limited for text-rich reasoning tasks. We highlight a key factor contributing to this limitation: models frequently arrive at correct final answers despite misperceiving visual information during intermediate steps. We define this phenomenon as Correct-but-Visually-Misgrounded Reasoning (CVMR). Because standard RLVR rewards only final-answer correctness, it fails to differentiate between properly grounded and misgrounded reasoning, reinforcing both equally. Through token-level analysis, we reveal that CVMR tokens exhibit distinct attention patterns that differ systematically from well-grounded ones. Based on this observation, we propose GRIT, a training framework that incorporates visual grounding into RLVR to mitigate the impact of CVMR. Furthermore, to address the lack of text-rich reasoning benchmarks that allow for systematic evaluation across text length and reasoning depth, we introduce GRIT-Bench. Experiments demonstrate that GRIT significantly improves both reasoning accuracy and grounding fidelity over existing RLVR methods.
