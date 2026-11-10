---
title: "Stabilizing Knowledge, Promoting Reasoning: Dual-Token Constraints for RLVR"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.15778"
tags: ["Archer", "RLVR", "熵感知裁剪"]
---

# Stabilizing Knowledge, Promoting Reasoning: Dual-Token Constraints for RLVR

论文提出熵感知的双token约束RLVR框架Archer，对推理token与知识token施加差异化裁剪与KL，在数学推理与代码生成上优于强基线。

[阅读原文](https://arxiv.org/abs/2507.15778)

## 内容

arXiv:2507.15778v3 Announce Type: replace
Abstract: Reinforcement Learning with Verifiable Rewards (RLVR) has become an effective post-training method for improving the reasoning abilities of Large Language Models (LLMs). However, existing methods mainly apply uniform optimization constraints across all tokens, ignoring their heterogeneous roles. Prior work shows that high-entropy tokens are closely tied to reasoning, while low-entropy tokens primarily encode factual knowledge, and recent approaches attempt to exploit this distinction by isolating token updates via masking or asynchronous training. We argue that retaining training signals across token types can lead to more effective learning. To address this, we propose Archer, an entropy-aware RLVR framework with dual-token constraints that preserves joint optimization while modulating update strength across token types. Our method introduces response-level entropy normalization for stable token classification and applies differentiated clipping ranges and KL regularization to encourage exploration on reasoning tokens while preserving knowledge tokens. Experiments on mathematical reasoning and code generation benchmarks show that Archer consistently outperforms strong baselines across multiple model scales, improving both pass@1 and pass@K performance. These results highlight the importance of respecting sequence-level dependencies when designing fine-grained RL optimization strategies for LLMs. The code is available at https://github.com/wizard-III/ArcherCodeR.
