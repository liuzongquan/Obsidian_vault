---
title: "SPARK: Learning from Verification in Speculative GRPO Rollouts"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.04962"
tags: ["GRPO", "推测解码", "SPARK"]
---

# SPARK: Learning from Verification in Speculative GRPO Rollouts

提出SPARK利用目标模型验证反馈改进草稿模型，平均提升GRPO训练加速32.2%和8.5%。

[阅读原文](https://arxiv.org/abs/2608.04962)

## 内容

arXiv:2608.04962v2 Announce Type: replace-cross
Abstract: Group Relative Policy Optimization (GRPO) has become a standard approach for improving the reasoning abilities of large language models, but its training is costly because each step requires generating many long reasoning responses. Recent methods use speculative decoding to accelerate the rollouts, where a draft model proposes tokens that the target model verifies. However, we find that the draft model repeatedly misses the same tokens within a response and across responses in the same GRPO group, and the verification feedback on these misses is not used to update the draft during the rollout. Motivated by this analysis, we introduce SPARK, a lightweight self-adaptive mechanism designed to enhance draft models used in speculative GRPO training. SPARK leverages target verification feedback to refine draft predictions during generation while preserving their existing training procedures. Averaged across 21 model-dataset settings, SPARK improves generation speedup by 32.7% and 11.4%, and end-to-end GRPO training speedup by 32.2% and 8.5%, over EAGLE3-style and DFlash-style baselines, respectively.
