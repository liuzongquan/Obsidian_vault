---
title: "Learning from Failures via Privileged Self-Distillation in VLAs for Autonomous Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02720"
tags: ["失败自蒸馏", "VLA", "自动驾驶"]
---

# Learning from Failures via Privileged Self-Distillation in VLAs for Autonomous Driving

CritiqueWheel用失败轨迹的文本批评做特权自蒸馏，在WOD-E2E与NAVSIM上取得最优规划表现。

[阅读原文](https://arxiv.org/abs/2612.02720)

## 内容

arXiv:2612.02720v1 Announce Type: new
Abstract: Open-source vision-language-action (VLA) models for autonomous driving can make systematic errors on challenging scenarios, and additional supervised training can exacerbate these failures. Privileged self-distillation promises to convert information available at training time into improvements in a deployment-time policy. We introduce CritiqueWheel, a critique-privileged self-distillation framework that uses critiques of a model's failures as privileged supervision for trajectory-producing VLAs. After pretraining a driving VLA, we mine poor trajectory predictions and generate textual critiques with a VLM critic that diagnose each error using the ground-truth trajectory. We use the failed trajectory and critique as privileged context for a teacher, then distill its behavior into a student that receives only deployment-time inputs. To prevent the teacher from over-relying on information unavailable to the student, we introduce a privileged information bottleneck that regularizes it toward the original unprivileged VLA. We find that the most accurate privileged teacher is not the best distillation target, revealing a trade-off between exploiting corrective feedback and preserving distillability. Compared with continued supervised training, standard self-distillation, and variants without informative feedback, our method substantially improves downstream driving metrics. On the WOD-E2E benchmark, CritiqueWheel achieves state-of-the-art rater feedback score; on NAVSIM benchmarks, it improves pseudo-closed-loop planning across multiple VLA backbones and continues to improve over repeated cycles of failure mining. Our results demonstrate that self-distilling corrective critiques can turn privileged information available only during training into improved deployment-time policies, while showing that controlling teacher reliance on this information is important for effective transfer.
