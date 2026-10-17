---
title: "Mine, Sample, Render: Test-Time Diversity Alignment Of Generative Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21185"
tags: ["MSR", "测试时多样性", "生成模型"]
---

# Mine, Sample, Render: Test-Time Diversity Alignment Of Generative Models

论文提出 Mine-Sample-Render 测试时方法，从语料挖掘类别模式再采样渲染，提升生成输出的分布对齐与多样性。

[阅读原文](https://arxiv.org/abs/2610.21185)

## 内容

arXiv:2610.21185v1 Announce Type: new
Abstract: Modern generative models produce high-quality individual outputs but struggle to sample diversely, even when explicitly instructed to do so. We introduce MINE-SAMPLE-RENDER (MSR), a test-time approach that externalizes the diversity into an explicit, corpus-derived sampling procedure. Our pipeline (i) mines an interpretable categorical schema from a corpus of real artifacts and supplies statistics for sampling; (ii) samples attribute configurations from the corpus-derived statistics; (iii) uses a generative model purely as a conditional renderer of a sampled configuration. Across weather report generation, user simulation, webpage design, text-to-image generation, and agent-generated 3D assets, we evaluate the diversity and output quality of MSR-guided generation and show that MSR improves alignment with corpus distributions and diversity of generated outputs.
