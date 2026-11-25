---
title: "RECAP: Training Long-horizon LLM Agents with Context Compaction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31258"
tags: ["RECAP", "上下文压缩", "长程Agent"]
---

# RECAP: Training Long-horizon LLM Agents with Context Compaction

提出RECAP强化学习框架，以行为失真目标联合监督摘要生成与压缩后动作，BrowseComp-plus与SWE-bench Verified分别提升4.6和4.3个百分点。

[阅读原文](https://arxiv.org/abs/2611.31258)

## 内容

arXiv:2611.31258v1 Announce Type: cross
Abstract: Context compaction enables large language model agents to tackle long-horizon tasks within limited context budgets by replacing interaction histories with compressed summaries. However, learning effective compaction jointly with the agent policy remains challenging, as summaries affect task success over many subsequent interactions. We introduce RECAP, a reinforcement learning (RL) framework based on the principle that a summary should preserve the behavior induced by the original interaction history. We formalize this principle with a behavior distortion objective that measures the divergence between the agent's subsequent behavior under compressed and original contexts. We show that the gradient of the distortion objective decomposes into two complementary learning signals: distortion-based reward for summary generation and self-distillation for subsequent actions. Experiments on Qwen3.5-4B show that RECAP consistently outperforms the task-reward-only RL baselines on both environments, leading to an absolute improvement of 4.6% and 4.3% on BrowseComp-plus and SWE-bench Verified, respectively. Ablations further highlight the value of jointly supervising summary generation and post-compaction behavior for RECAP.
