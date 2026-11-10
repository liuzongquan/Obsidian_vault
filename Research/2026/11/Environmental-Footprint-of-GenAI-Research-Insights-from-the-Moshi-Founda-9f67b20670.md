---
title: "Environmental Footprint of GenAI Research: Insights from the Moshi Foundation Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.11154"
tags: ["Moshi", "碳足迹", "生命周期评估"]
---

# Environmental Footprint of GenAI Research: Insights from the Moshi Foundation Model

以7B语音模型Moshi为例做全生命周期算力与环境评估，量化各训练阶段、失败实验与消融的GPU耗时、能耗、水耗与排放。

[阅读原文](https://arxiv.org/abs/2604.11154)

## 内容

arXiv:2604.11154v2 Announce Type: replace
Abstract: New multi-modal large language models (MLLMs) are continuously being trained and deployed, following rapid development cycles. This generative AI frenzy is driving steady increases in energy consumption, greenhouse gas emissions, and a plethora of other environmental impacts linked to datacenter construction and hardware manufacturing. Mitigating the environmental consequences of GenAI remains challenging due to an overall lack of transparency by the main actors in the field. Even when the environmental impacts of specific models are mentioned, they are typically restricted to the carbon footprint of the final training run, omitting the research and development stages.
In this work, we explore the impact of GenAI research through a fine-grained analysis of the compute spent to create Moshi, a 7B-parameter speech-text foundation model for real-time dialogue developed by Kyutai, a leading privately funded open science AI lab. For the first time, our study dives into the anatomy of compute-intensive MLLM research, quantifying the GPU-time invested in specific model components and training phases, as well as early experimental stages, failed training runs, debugging, and ablation studies. Additionally, we assess the environmental impacts of creating Moshi from beginning to end using a life cycle assessment methodology: we quantify energy and water consumption, greenhouse gas emissions, and mineral resource depletion associated with the production and use of datacenter hardware.
Although Moshi is a specific case study, its development involves research stages common to most GenAI R&D pipelines. Our analysis therefore supports general practical recommendations for reducing compute usage and environmental impacts, while paving the way toward more sustainable MLLM research.
