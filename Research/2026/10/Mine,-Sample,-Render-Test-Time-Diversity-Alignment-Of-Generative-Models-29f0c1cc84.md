---
title: "Mine, Sample, Render: Test-Time Diversity Alignment Of Generative Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21185"
tags: ["MSR", "测试时多样性", "生成模型"]
---

# Mine, Sample, Render: Test-Time Diversity Alignment Of Generative Models

提出Mine-Sample-Render将多样性外化为语料采样过程，在天气报告、用户模拟、网页设计与文生图等任务上提升分布对齐。

[阅读原文](https://arxiv.org/abs/2610.21185)

## 内容

arXiv:2610.21185v1 Announce Type: new
Abstract: Modern generative models produce high-quality individual outputs but struggle to sample diversely, even when explicitly instructed to do so. We introduce MINE-SAMPLE-RENDER (MSR), a test-time approach that externalizes the diversity into an explicit, corpus-derived sampling procedure. Our pipeline (i) mines an interpretable categorical schema from a corpus of real artifacts and supplies statistics for sampling; (ii) samples attribute configurations from the corpus-derived statistics; (iii) uses a generative model purely as a conditional renderer of a sampled configuration. Across weather report generation, user simulation, webpage design, text-to-image generation, and agent-generated 3D assets, we evaluate the diversity and output quality of MSR-guided generation and show that MSR improves alignment with corpus distributions and diversity of generated outputs.
