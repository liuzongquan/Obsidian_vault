---
title: "SOAR: Source-Aware Reinforcement Learning with Precise Credit Assignment for Search Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13157"
tags: ["SOAR", "搜索智能体", "来源感知RL"]
---

# SOAR: Source-Aware Reinforcement Learning with Precise Credit Assignment for Search Agents

提出SOAR来源感知强化学习，分离内外知识并加来源一致奖励，3B/7B提升7.3%/5.4%，证据编造降74.8%。

[阅读原文](https://arxiv.org/abs/2610.13157)

## 内容

arXiv:2610.13157v1 Announce Type: new
Abstract: Reinforcement learning (RL) for search agents often suffers from evidence fabrication, a failure mode where agents bypass external information ($E\_{ext}$) and fabricate an incorrect answer. We argue that this fabrication arises from an over-reliance on unreliable internal knowledge ($E\_{int}$) as shortcuts due to the inherent opacity of reasoning trajectories. To address this, we propose SOAR (SOurce-Aware Reinforcement learning), a paradigm that transforms monolithic reasoning into source-explicit trajectories. SOAR (i) disentangles $E\_{ext}$ and $E\_{int}$ into parallel, observable streams via a Source-Aware Workflow, and (ii) incorporates Source-Consistent Reward to guide the policy evolution. By making information-source attribution explicit, SOAR enables precise credit assignment between different knowledge streams. Evaluations show that SOAR outperforms baselines on 3B and 7B backbones by 7.3% and 5.4%, while reducing evidence fabrication by 74.8%. These confirm that SOAR significantly improves performance on knowledge-intensive benchmarks while effectively mitigating evidence fabrication, fostering more faithful and grounded reasoning with enhanced robustness.
