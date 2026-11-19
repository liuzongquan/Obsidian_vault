---
title: "CADMAGEDDON: High-Fidelity CAD Reconstruction with Local Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22563"
tags: ["CADMAGEDDON", "网格重建", "本地推理"]
---

# CADMAGEDDON: High-Fidelity CAD Reconstruction with Local Inference

论文开源可从网格重建可编辑CAD的Agent，用27B模型在单GPU本地运行并超越前沿模型方案。

[阅读原文](https://arxiv.org/abs/2611.22563)

## 内容

arXiv:2611.22563v2 Announce Type: replace
Abstract: CAD practitioners often work with proprietary parts that they are unwilling to share with external services. For individuals and small companies, bringing this work in-house also requires computational resources they can afford. We introduce CADMAGEDDON, an open-source agent that reconstructs editable CAD from meshes and can run locally on single-GPU systems and current-generation laptops. The method decomposes this complex task into a chain of simple visual decisions about what to construct and what to correct. Geometric tools support precise construction, allowing the agent to focus on visual reasoning. Using the mid-sized Qwen3.8-27B model, CADMAGEDDON outperforms prior approaches, including systems based on frontier models, in reconstruction quality on all the main benchmarks. CADMAGEDDON integrates with FreeCAD, bringing its reconstructions into practitioners' existing CAD workflows. Code: https://github.com/kulibinai/cadmageddon
