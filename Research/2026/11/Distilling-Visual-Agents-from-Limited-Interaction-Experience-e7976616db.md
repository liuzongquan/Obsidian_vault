---
title: "Distilling Visual Agents from Limited Interaction Experience"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28618"
tags: ["视觉Agent", "在线蒸馏", "少样本"]
---

# Distilling Visual Agents from Limited Interaction Experience

论文研究少量交互经验蒸馏视觉Agent，4条固定轨迹使4B学生模型在Navigation上从49.17%升至82.08%。

[阅读原文](https://arxiv.org/abs/2611.28618)

## 内容

arXiv:2611.28618v1 Announce Type: new
Abstract: How much interaction experience is needed to distill a capable visual agent? We study learning from few tasks and recorded interaction histories. Our framework selects representative trajectories using skill-context coverage and ordered visual-decision similarity. On-policy distillation (OPD) learns through fresh interaction on selected tasks or fresh student responses at fixed histories. Across Navigation, Sokoban, and spatial mapping, even one online training task supports transfer to other tasks. Four fixed trajectories raise a 4B student's success from 49.17% to 82.08% on standard Navigation and from 60.16% to 85.55% on Sokoban, recovering over 90% of the measured gap to a 27B teacher on these panels. On an independent Navigation panel, replay improves success from 45.83% to 76.67%, retaining 91.36% of the same-task online gain without new interaction during optimization. Training repetitions, matched supervised fine-tuning (SFT), and a 9B extension further support the value of compact experience.
