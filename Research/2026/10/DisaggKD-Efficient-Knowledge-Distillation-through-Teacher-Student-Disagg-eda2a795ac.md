---
title: "DisaggKD: Efficient Knowledge Distillation through Teacher-Student Disaggregation and a Fused Loss"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17644"
tags: ["DisaggKD", "知识蒸馏", "教师学生分离"]
---

# DisaggKD: Efficient Knowledge Distillation through Teacher-Student Disaggregation and a Fused Loss

DisaggKD将教师与学生跨节点分离，用行窗口融合损失实现精确全词表蒸馏。

[阅读原文](https://arxiv.org/abs/2610.17644)

## 内容

arXiv:2610.17644v1 Announce Type: cross
Abstract: Knowledge distillation (KD) frameworks place teacher and student on the same GPUs, so per-GPU memory limits the teachers that fit. DisaggKD separates them across nodes: teacher replicas stream hidden states to the student, a KD loss over row windows and vocabulary shards equals the full-vocabulary loss in exact arithmetic without forming the full-vocabulary logits, and a prefetch ring paces producer and trainer. Closed-form memory and traffic models locate the memory limits of each layout. On the Qwen3.5-35B-A3B to 9B pair, the disaggregated layout matches the LM loss of the colocated run with the same loss and is faster than that run; our fused loss also lets a colocated run train on as few nodes at faster speed, while the split is memory efficient when the student spans several nodes. On the larger pairs, colocated runs with a fused loss still run OOM where the split trains, because teacher weights and student states fill the budget.
