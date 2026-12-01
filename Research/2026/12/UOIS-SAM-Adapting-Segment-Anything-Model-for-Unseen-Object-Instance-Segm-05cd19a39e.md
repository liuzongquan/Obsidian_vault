---
title: "UOIS-SAM: Adapting Segment Anything Model for Unseen Object Instance Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2409.15481"
tags: ["UOIS-SAM", "零样本分割", "机器人抓取"]
---

# UOIS-SAM: Adapting Segment Anything Model for Unseen Object Instance Segmentation

冻结SAM并用10%合成场景适配，提升零样本物体实例分割与抓取成功率。

[阅读原文](https://arxiv.org/abs/2409.15481)

## 内容

arXiv:2409.15481v2 Announce Type: replace-cross
Abstract: Zero-shot Object Instance Segmentation is crucial for autonomous robots operating in unstructured environments. Previous approaches often rely on full supervision from large-scale synthetic tabletop datasets for task-specific training. In this paper, we propose UOIS-SAM, a data-efficient framework for zero-shot object instance segmentation that adapts frozen promptable segmentation models using limited synthetic supervision. UOIS-SAM links three stages: (i) a Heatmap-based Prompt Generator to generate point prompts on foreground objects, (ii) an Object-Level Quality Adapter to estimate candidate quality for individual visible objects, and (iii) Global Candidate Selection and Integration to consolidate masks into a coherent instance set using these estimates, spatial overlap, and containment. We conduct extensive experiments on OCID, OSD, and the photometrically challenging HouseCat6D dataset. Using only 10\% of Tabletop Object Dataset (TOD) training scenes for task adaptation, UOIS-SAM achieves the highest Overlap and Boundary F-measures among compared methods across all three benchmarks, demonstrating strong data efficiency and robustness in tabletop clutter. Downstream robotic grasping evaluations further show improved Target AP@10 on SuctionNet-1Billion and higher execution success rates in real-world robotic experiments, including cluttered scenes with transparent and reflective objects. \emph{We will release our code, model, and data for both training and evaluation upon publication.}
