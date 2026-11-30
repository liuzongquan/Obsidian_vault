---
title: "Disentangling Policy Design in Task-Driven MRI Acquisition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37548"
tags: ["MRI采集", "策略设计", "强化学习"]
---

# Disentangling Policy Design in Task-Driven MRI Acquisition

系统分析任务驱动MRI采集中的策略设计，比较输入、优化与动作空间对诊断性能的影响。

[阅读原文](https://arxiv.org/abs/2611.37548)

## 内容

arXiv:2611.37548v1 Announce Type: new
Abstract: Task-driven magnetic resonance imaging (MRI) aims to reduce scan time by prioritizing measurements relevant to automated diagnostic prediction. Recent methods use reinforcement learning to optimize acquisition policies that guide the sequential selection of measurement readouts, yet how policy design shapes the trade-off between acquisition cost and diagnostic performance remains unclear. In this paper, we examine three key design axes in a controlled setting: (i) policy inputs, comparing patient-dependent readout selection with learned sequences shared across scans; (ii) policy optimization, comparing greedy optimization of immediate rewards with longer-horizon strategies; and (iii) action space, evaluating different readout geometries, such as Cartesian lines and radial spokes, across diagnostic tasks. We also investigate unifying these geometries into a shared action space, termed a Bank of Readouts (BoR), where policies can learn which geometries to use and how to combine them for each task. We evaluate these choices on three pathology prediction tasks on the NYU fastMRI knee and brain datasets at fixed acceleration factors and under confidence-based stopping. Our results provide three main takeaways: (i) in contrast to reported benefits in prior work, patient-dependent inputs offer no consistent advantage over learned shared sequences; (ii) greedy learning performs competitively with longer-horizon optimization; and (iii) different tasks favor different readout geometries, while BoR is competitive with the strongest single-geometry alternatives. We believe that our findings help identify which aspects of policy design yield measurable gains and prioritize directions for future research.
