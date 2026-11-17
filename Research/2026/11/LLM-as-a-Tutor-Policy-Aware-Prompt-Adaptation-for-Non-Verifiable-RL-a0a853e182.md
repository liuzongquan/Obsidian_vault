---
title: "LLM-as-a-Tutor: Policy-Aware Prompt Adaptation for Non-Verifiable RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.04412"
tags: ["LLM-as-a-Tutor", "提示自适应", "非可验证RL"]
---

# LLM-as-a-Tutor: Policy-Aware Prompt Adaptation for Non-Verifiable RL

让LLM担任导师，对提示追加原子约束以匹配策略能力，在三个指令遵循基准上优于基线。

[阅读原文](https://arxiv.org/abs/2607.04412)

## 内容

arXiv:2607.04412v3 Announce Type: replace
Abstract: Reinforcement learning (RL) for non-verifiable instruction following increasingly relies on LLM judges with prompt-specific rubrics as reward signals. While recent methods adapt these rubrics to the evolving policy during training, the training prompts themselves remain static, drawn from fixed corpora. This static approach often results in a critical misalignment between prompt difficulty and policy capability, leaving the judge unable to recover a discriminative reward signal when prompts fail to elicit quality variance among rollouts. To address this misalignment, we introduce LLM-as-a-Tutor, a framework that extends the LLM's role from judge to tutor: a single model serves as an examiner that pairwise-compares policy rollouts to detect non-challenging prompts, and as a generator that appends atomic constraints to them. This append-only design preserves the original prompt while adding constraints to increase difficulty in step with the policy's capability, producing a self-calibrating training signal without external difficulty schedules. On three complex instruction-following benchmarks, our method outperforms both policy-unaware baselines and prior policy-adaptive methods that adapt rubrics or rewrite prompts, on average and on four of five metrics, suggesting prompt adaptation as an underexplored axis of policy-awareness in non-verifiable RL for constraint-heavy instruction following.
