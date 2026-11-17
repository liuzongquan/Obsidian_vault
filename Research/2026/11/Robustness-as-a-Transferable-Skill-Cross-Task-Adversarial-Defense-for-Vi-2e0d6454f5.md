---
title: "Robustness as a Transferable Skill: Cross-Task Adversarial Defense for Vision-Language-Action Policies"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18702"
tags: ["VLA鲁棒性", "对抗防御", "SN-TRV"]
---

# Robustness as a Transferable Skill: Cross-Task Adversarial Defense for Vision-Language-Action Policies

验证源任务学到的鲁棒性可迁移至目标任务VLA策略，提出源范数校准向量，真机对抗贴片下成功率由20.3%升至45.8%。

[阅读原文](https://arxiv.org/abs/2611.18702)

## 内容

arXiv:2611.18702v1 Announce Type: cross
Abstract: Vision-Language-Action (VLA) policies are vulnerable to adversarial visual perturbations, while defenses often require task-specific adversarial fine-tuning. We investigate whether robustness learned on source manipulation tasks can protect independently specialized target policies without target-side adversarial training. We first show that even a single source defense update improves robustness on held-out tasks, establishing cross-task defense reuse independently of multi-source aggregation. To combine source updates, we introduce Source-Norm Transferable Robustness Vector (SN-TRV), which retains the direction of their mean while calibrating its magnitude using source-update norms. The resulting update is applied to the target visual encoder without target adversarial data, target-side gradient optimization, or additional inference modules. Evaluations across three VLA backbones, fixed and adaptive attacks, and different source defense recipes show improved robustness over naive averaging and identify limits in attack coverage. Physical PiPER trials increase average success under printed adversarial patches from 20.3% to 45.8%.
