---
title: "SleepMaMi: A Universal Sleep Foundation Model for Integrating Macro- and Micro-structures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.07628"
tags: ["SleepMaMi", "睡眠分期", "基础模型"]
---

# SleepMaMi: A Universal Sleep Foundation Model for Integrating Macro- and Micro-structures

提出睡眠基础模型SleepMaMi，用宏/微双编码器分别建模整夜结构与信号形态，在超2万份多导睡眠记录上预训练并跨下游任务泛化。

[阅读原文](https://arxiv.org/abs/2602.07628)

## 内容

arXiv:2602.07628v3 Announce Type: replace
Abstract: While the shift toward unified foundation models has revolutionized many deep learning domains, sleep medicine remains largely restricted to task-specific models that focus on localized micro-structure features. These approaches often neglect the rich, multi-modal context of Polysomnography (PSG) and fail to capture the global macro-structure of a full night's sleep. To address this, we introduce SleepMaMi , a Sleep Foundation Model engineered to master both hour-long sleep architectures and fine-grained signal morphologies. Our framework utilizes a hierarchical dual-encoder design: a Macro-Encoder to model full-night temporal dependencies and a Micro-Encoder to capture short-term characteristics from biosignals. Macro-Encoder is trained via Demographic-Guided Contrastive Learning, which aligns overnight sleep patterns with objective subject metadata, such as age, sex and BMI to refine global representations. Micro-Encoder is optimized via a hybrid Masked Autoencoder (MAE) and multi-modal contrastive objective. Pre-trained on a massive corpus of $>$20,000 PSG recordings (158K hours),SleepMaMi outperforms or matches state-of-the-art existing foundation models across a diverse suite of downstream tasks, demonstrating superior generalizability and label-efficient adaptation for clinical sleep analysis.
