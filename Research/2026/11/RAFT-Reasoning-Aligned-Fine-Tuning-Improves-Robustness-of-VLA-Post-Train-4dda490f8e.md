---
title: "RAFT: Reasoning-Aligned Fine-Tuning Improves Robustness of VLA Post-Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04368"
tags: ["RAFT", "VLA后训练", "推理对齐"]
---

# RAFT: Reasoning-Aligned Fine-Tuning Improves Robustness of VLA Post-Training

提出RAFT两阶段后训练，DROID真机分布外成功率从27.9%升至75%。

[阅读原文](https://arxiv.org/abs/2611.04368)

## 内容

arXiv:2611.04368v1 Announce Type: cross
Abstract: Adapting a generalist vision-language-action (VLA) policy to a target task with limited demonstrations can improve nominal task success while reducing robustness to variations in appearance, objects, and instructions. We introduce reasoning-aligned fine-tuning (RAFT), a two-stage post-training procedure: RAFT first trains low-rank adapters on task-relevant reasoning annotations, then freezes them while fine-tuning the policy on action demonstrations. On a physical DROID robot, RAFT achieves $75.0\%$ out-of-distribution success, compared with $27.9\%$ for plain fine-tuning; on a multi-stage bimanual YAM task, it reaches $70.0\%$ mean success, compared with $36.0\%$ for the strongest baseline. RAFT also improves success under visual, object, and instruction shifts in simulated pick-and-place and open-drawer tasks. Compared with plain fine-tuning, RAFT policies place more attention on annotated task regions and yield higher linear-probe accuracy for object identity in later layers. A broader reasoning-data mixture further improves downstream success across demonstration budgets.
