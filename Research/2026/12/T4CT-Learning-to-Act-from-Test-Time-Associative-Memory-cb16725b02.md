---
title: "T4CT: Learning to Act from Test-Time Associative Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40505"
tags: ["T4CT", "视觉语言动作", "联想记忆"]
---

# T4CT: Learning to Act from Test-Time Associative Memory

用动作读出训练测试时联想记忆并初始化流生成，提升非马尔可夫操作任务成功率。

[阅读原文](https://arxiv.org/abs/2611.40505)

## 内容

arXiv:2611.40505v1 Announce Type: cross
Abstract: Vision-language-action policies can retain past cues yet fail to use them when selecting actions. Our analysis identifies one source of this gap: partially noised training actions can reveal the intended choice during flow-matching training, reducing the incentive to learn how action selection depends on memory. We propose T4CT, which trains test-time associative memory through an action readout and uses this readout to initialize flow generation. An action readout predicts a chunk from the current observation and retrieved memory without access to the noised training action. Our analysis demonstrates that direct readout supervision drives cue-guided action selection, while initializing the flow from the readout pairs that choice with continuous refinement to improve over starting from a Gaussian source. Across MIKASA-Robo-VLA and RMBench, T4CT achieves competitive or higher average success than prior memory-augmented baselines, and we further evaluate it on real-world non-Markovian manipulation tasks.
