---
title: "MultiChartNet: Task-Aware Data Generation for Multi-Panel Chart Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02690"
tags: ["MultiChartNet", "多面板图表", "数据集"]
---

# MultiChartNet: Task-Aware Data Generation for Multi-Panel Chart Understanding

发布240万样本多面板图表理解数据集，源自29万真实表格，显著提升跨面板组合推理。

[阅读原文](https://arxiv.org/abs/2612.02690)

## 内容

arXiv:2612.02690v1 Announce Type: cross
Abstract: Understanding multi-panel charts requires vision-language models (VLMs) to integrate information across related views and perform complex reasoning beyond individual chart interpretation. However, large-scale, grounded supervision aligned with cross-panel reasoning tasks remains limited. We introduce MultiChartNet, a large-scale dataset for multi-panel chart understanding, constructed from real-world tables through task-aware semantic view planning. Rather than generating charts independently, our planner selects and organizes source-table information into complementary views according to learning objectives. These views are rendered into coordinated multi-panel charts using executable plotting code, while inter-view semantic relationships and rationales guide QA generation, and source-cell references enable answer computation and verification. This framework supports scalable, verifiable supervision across five task families: reconstruction, summarization, comparison, compositional reasoning, and verification. MultiChartNet contains 2.4 million training examples derived from 292,341 real-world tables, with automated checks for numerical consistency and visual quality. Experiments across three VLM families demonstrate that both task-specific and joint training improve chart understanding, particularly cross-panel compositional reasoning. Compact models trained on MultiChartNet outperform substantially larger open-weight models on our test set and show promising transfer to public chart benchmarks. The dataset will be publicly available to the research community at: https://huggingface.co/datasets/ibm-granite/ChartNet/viewer/multichart.
