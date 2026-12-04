---
title: "SLED-LoRA: Streaming LoRA Expert Discovery for Metadata-Free Continual Adaptation of Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05200"
tags: ["SLED-LoRA", "持续学习", "专家发现"]
---

# SLED-LoRA: Streaming LoRA Expert Discovery for Metadata-Free Continual Adaptation of Large Language Models

SLED-LoRA用残差MDL专家发现实现无元数据流式适配，在四个Qwen3规模上准确率最高。

[阅读原文](https://arxiv.org/abs/2612.05200)

## 内容

arXiv:2612.05200v1 Announce Type: new
Abstract: Large language models deployed in changing environments must continually adapt to data from evolving domains and semantic regions. Multi-LoRA systems provide a modular solution by assigning different data regions to specialized adapters. Existing approaches typically assume predefined task partitions, expert libraries, or supervised routing signals, which are unavailable when continual streams lack task and class metadata. Conventional continual-learning protocols often impose explicit task boundaries and abrupt task switches, making them poorly suited to mixed metadata-free streams. To enable controlled evaluation, we introduce Block-Transition Dirichlet Without-Replacement (BTD-WR), which reorganizes examples from static benchmarks into phase-ordered streams whose semantic composition evolves through gradual block transitions, stochastic within-phase mixtures, and without-replacement sampling. We propose SLED-LoRA, a streaming LoRA expert framework centered on Residual-MDL Expert Discovery (R-MED). R-MED reuses experts whose coverage regions contain incoming representations and opens a new expert only when a residual group satisfies the minimum-size and MDL-based opening criteria. Each sample has one primary expert that updates expert geometry; ambiguous boundary samples also train neighboring adapters without updating their centers or radii. The same geometry is reused for non-parametric routing. Experiments show that SLED-LoRA achieves the highest metadata-free accuracy under gradual mixed streams across three backbones and all four Qwen3 scales, and outperforms the strongest baselines in both class-incremental and joint settings without using class metadata. Code is available at https://github.com/ManFenn/SLED-LoRA.
