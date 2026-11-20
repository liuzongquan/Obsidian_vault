---
title: "FlowDrive: moderated flow matching with data balancing for trajectory planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.21961"
tags: ["FlowDrive", "流匹配", "nuPlan"]
---

# FlowDrive: moderated flow matching with data balancing for trajectory planning

提出结合轨迹模式重加权与适度引导的条件整流流规划器，在nuPlan等基准达SOTA。

[阅读原文](https://arxiv.org/abs/2509.21961)

## 内容

arXiv:2509.21961v4 Announce Type: replace-cross
Abstract: Learning-based planners are sensitive to the long-tailed distribution of driving data. Common maneuvers dominate datasets, while dangerous or rare scenarios are sparse. This imbalance can bias models toward the frequent cases and degrade performance on critical scenarios. To tackle this problem, we compare balancing strategies for sampling training data and find reweighting by trajectory pattern an effective approach. We then present FlowDrive, a flow-matching trajectory planner that learns a conditional rectified flow to map noise directly to trajectory distributions with few flow-matching steps. We further introduce moderated, in-the-loop guidance that injects small perturbation between flow steps to systematically increase trajectory diversity while remaining scene-consistent. On nuPlan and the interaction-focused interPlan benchmarks, FlowDrive achieves state-of-the-art results among learning-based planners and approaches methods with rule-based refinements. After adding moderated guidance and light post-processing (FlowDrive\*), it achieves overall state-of-the-art performance across nearly all benchmark splits. Our code is available at https://github.com/einsteinguang/flow\_drive\_planner.
