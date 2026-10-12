---
title: "Beyond Binary Verifiable Rewards: Behavioral Self-Rewarding for SWE Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12598"
tags: ["BSR", "SWE-bench", "自我奖励"]
---

# Beyond Binary Verifiable Rewards: Behavioral Self-Rewarding for SWE Agents

提出行为自我奖励BSR，让策略比较同一任务同等验证结果轨迹的调试行为并转为辅助奖励，在SWE-bench Verified与Live上稳定提升Qwen3-14B/32B表现。

[阅读原文](https://arxiv.org/abs/2610.12598)

## 内容

arXiv:2610.12598v1 Announce Type: new
Abstract: Reinforcement learning with verifiable rewards (RLVR) provides reliable supervision for software engineering agents through executable tests, but binary rewards fail to distinguish trajectories with substantially different debugging quality. We investigate whether the current policy can judge its own trajectories and use these judgments to improve task performance without a separately trained reward model. To this end, we introduce Behavioral Self-Rewarding (BSR), a reward-refinement method that reuses the policy to compare observable debugging behavior among trajectories from the same task with the same verifier outcome. BSR aggregates pairwise preferences into task-local scores and converts them into bounded auxiliary rewards, introducing reward contrast while preserving the verifier-defined pass/fail ordering. This provides additional supervision from already-collected trajectories without requiring new environment interactions. Experiments on SWE-bench Verified and SWE-bench-Live show consistent improvements across the evaluated Qwen3-14B and Qwen3-32B configurations, supporting using the policy's own comparative judgments as a complementary learning signal for training software engineering agents.
