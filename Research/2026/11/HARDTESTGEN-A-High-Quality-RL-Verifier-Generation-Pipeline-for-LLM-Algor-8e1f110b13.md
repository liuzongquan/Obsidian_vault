---
title: "HARDTESTGEN: A High-Quality RL Verifier Generation Pipeline for LLM Algorithmic Coding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.24098"
tags: ["HARDTESTGEN", "测试用例合成", "代码验证器"]
---

# HARDTESTGEN: A High-Quality RL Verifier Generation Pipeline for LLM Algorithmic Coding

论文提出自动合成高质量测试用例的HARDTESTGEN，发布2.66万题数据集，验证精度提升11.22个百分点并改善下游强化学习训练。

[阅读原文](https://arxiv.org/abs/2505.24098)

## 内容

arXiv:2505.24098v2 Announce Type: replace
Abstract: Verifiers provide important reward signals for reinforcement learning of large language models (LLMs). However, it is challenging to develop or create reliable verifiers, especially for code generation tasks. A well-disguised wrong solution program may only be detected by carefully human-written edge cases that are difficult to synthesize automatically. To address this issue, we propose HARDTESTGEN, an approach to synthesize high-quality test cases for algorithmic coding problems. We curate a comprehensive algorithmic programming dataset HARDTESTS with 26.6k problems and high-quality synthetic tests. Compared with existing tests, HARDTESTGEN tests demonstrate significantly higher accuracy in verifying LLM-generated code (+11.22 percentage points in precision, the percentage of actually correct code within the predicted correct ones). We also show that downstream post-training -- including rejection sampling and reinforcement learning (RL) -- using HARDTESTS verifier results in improved performance of LLM code generation. We open-source our dataset and synthesis pipeline at https://leililab.github.io/HardTests/.
