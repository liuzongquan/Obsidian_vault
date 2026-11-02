---
title: "KEEPER: Learning Control-Sufficient Textual Memory for Long-Horizon LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41482"
tags: ["递归文本记忆", "自一致性偏差", "长程Agent"]
---

# KEEPER: Learning Control-Sufficient Textual Memory for Long-Horizon LLM Agents

定义自一致性偏差并比较四种辅助目标在递归文本记忆中的作用，奖励相关预测在离线强化学习前后任务表现最佳。

[阅读原文](https://arxiv.org/abs/2610.41482)

## 内容

arXiv:2610.41482v1 Announce Type: cross
Abstract: Recursive textual memory can carry earlier errors into later updates, yet task performance alone does not establish memory reliability. We define self-consistency bias as the persistence of incorrect claims already present in the incoming memory. We present KEEPER, a comparative analysis of four auxiliary objectives along information-content and update-sensitivity axes within a shared recursive interface, examining how supervision targets relate to agent performance. Among evaluated conditions, reward-related prediction achieve the highest task performance before and after offline reinforcement learning, outperforming joint supervision. A claim-level analysis of one baseline trajectory documents error persistence despite corrective observations. Together, these analyses motivate evaluating error persistence and valid-information retention alongside task outcomes.
