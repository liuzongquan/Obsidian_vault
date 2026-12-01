---
title: "Same Scene, Different Story: Evaluating Robot Perception Across Scene Phases in the Wild"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38184"
tags: ["机器人感知", "场景阶段", "RPX"]
---

# Same Scene, Different Story: Evaluating Robot Perception Across Scene Phases in the Wild

发布RPX基准，用100个真实操作场景跨阶段评估49个感知模型，发现排名随提示方式与模态变化。

[阅读原文](https://arxiv.org/abs/2611.38184)

## 内容

arXiv:2611.38184v1 Announce Type: cross
Abstract: Robots increasingly pick perception models off the shelf, and their errors propagate to the actions that follow. Yet these models are ranked task by task on separate leaderboards, not on the same scene as a robot changes it. We present \coolname{} (Robot Perception X): 100 real-world scenes captured with commodity RGB-D sensors before, during, and after manipulation, plus an egocentric view, with ground truth shared across six perception tasks. Two diagnostics, phase robustness~$\Phi$ and worst-phase quality~$\mathcal{J}\_{\min}$, place every model on a common scale. Across 49 models and 65 zero-shot evaluations, the right model depends on the task and scene condition: depth and tracking show significant phase effects ($p{<}0.001$), rankings shift with prompting mode and input modality, and no evaluation reaches both $\mathcal{J}\_{\min}{\geq}0.75$ and $\Phi{\geq}0.86$. \coolname{} pinpoints the phases and scene difficulty tiers where each model struggles; the dataset and toolkit are public. The project page is at https://irvlutd.github.io/RPX
