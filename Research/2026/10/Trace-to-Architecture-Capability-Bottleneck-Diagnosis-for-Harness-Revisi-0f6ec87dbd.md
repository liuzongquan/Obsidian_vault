---
title: "Trace-to-Architecture: Capability Bottleneck Diagnosis for Harness Revision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16725"
tags: ["T2A", "能力瓶颈诊断", "Harness修订"]
---

# Trace-to-Architecture: Capability Bottleneck Diagnosis for Harness Revision

提出Trace-to-Architecture框架，用执行轨迹诊断并修订智能体Harness，在ALFWorld等上超出最强基线6.2-30.3分。

[阅读原文](https://arxiv.org/abs/2610.16725)

## 内容

arXiv:2610.16725v1 Announce Type: new
Abstract: Improving an LLM agent requires knowing what to change when it fails. Similar failures can require different fixes, and resolving one problem can expose another. We introduce Trace-to-Architecture (T2A), a framework that uses execution trajectories to determine what to change in an agent's harness and when those changes apply. A development agent diagnoses failures using execution evidence from successful and failed tasks, revises the corresponding harness components, and then checks whether target tasks improve, selected successful tasks remain successful, and the edits are actually triggered. New execution evidence guides subsequent diagnosis and revision. Across ALFWorld, ScienceWorld, and AppWorld, T2A achieves the highest aggregate score for all three evaluated task agents, exceeding their respective strongest baselines by 6.2--30.3 points. We also integrate T2A's diagnosis and validation procedures into Meta-Harness, improving the resulting harnesses' mean ScienceWorld score by 21.6 points from the same starting harness.
