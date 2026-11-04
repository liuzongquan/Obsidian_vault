---
title: "VidUEU-Agent: A Data-Curation Agent for Multimodal Understanding, Editing, and Unified Tasks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04418"
tags: ["VidUEU-Agent", "数据策展", "指令数据"]
---

# VidUEU-Agent: A Data-Curation Agent for Multimodal Understanding, Editing, and Unified Tasks

自动化Agent流水线从原始视频合成指令数据，构建10万样本VidUEU-100K数据集。

[阅读原文](https://arxiv.org/abs/2611.04418)

## 内容

arXiv:2611.04418v1 Announce Type: new
Abstract: The advancement of multimodal learning is heavily constrained by the scarcity and high annotation cost of high-quality instruction data. While raw videos offer an abundant and dynamic source of visual knowledge, transforming them into precise instruction data remains highly challenging. To bridge this gap, we present VidUEU-Agent, an automated pipeline that synthesizes instruction data from raw videos for multimodal understanding, editing, and unified tasks. VidUEU-Agent follows a four-stage pipeline: it performs global perception to filter low-quality shots, mines keyframes and multimodal signals, constructs metadata and routes the metadata to synthesize instruction samples. More importantly, our agent framework can autonomously iterate the data distribution based on downstream training results, thereby optimizing data quality, balance, and training effectiveness. Scaling this pipeline, we construct VidUEU-100K, a large-scale dataset of 100K training samples spanning multiple domains and tasks, providing a robust foundation for developing comprehensive multimodal capabilities. Extensive experiments demonstrate that fine-tuning baseline models on VidUEU-100K yields significant and consistent performance gains across diverse representative benchmarks, validating the effectiveness of our proposed agent framework and dataset.
