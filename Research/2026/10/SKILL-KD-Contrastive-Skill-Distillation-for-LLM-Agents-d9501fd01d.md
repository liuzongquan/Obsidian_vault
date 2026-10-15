---
title: "SKILL-KD: Contrastive Skill Distillation for LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.28048"
tags: ["SKILL-KD", "技能蒸馏", "对比学习"]
---

# SKILL-KD: Contrastive Skill Distillation for LLM Agents

提出SKILL-KD对比式技能蒸馏，将师生轨迹差异转为文本技能补丁，在五个智能体基准上提升冻结学生模型。

[阅读原文](https://arxiv.org/abs/2607.28048)

## 内容

arXiv:2607.28048v4 Announce Type: replace
Abstract: Skill-based prompting has become a practical mechanism for improving LLM agents, yet existing methods often treat skills as summaries of the agent's own experience or of successful demonstrations. This creates a mismatch for weaker student agents. A failed trajectory may not reveal the missing knowledge or strategy, while a teacher trajectory may be too implicit to internalize. We propose SKILL-KD, a contrastive skill distillation framework that treats skills as an explicit distillation medium between agents of different capabilities. Given a student failure and the teacher trajectory on the same task, SKILL-KD distills their actionable discrepancy into a textual skill patch, evaluates it by re-running the student, and iteratively refines it when the student still fails. To prevent skill drift from repeated local updates, SKILL-KD maintains trace-linked edit histories and performs Drift-Aware Skill Consolidation to decide whether each patch is added, merged, or skipped. Across five agent benchmarks and two student settings, SKILL-KD consistently improves frozen student agents over fixed-model adaptation baselines.
