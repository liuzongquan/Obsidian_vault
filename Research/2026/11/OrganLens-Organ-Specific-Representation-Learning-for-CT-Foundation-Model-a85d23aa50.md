---
title: "OrganLens: Organ-Specific Representation Learning for CT Foundation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.25164"
tags: ["OrganLens", "CT基础模型", "器官表征"]
---

# OrganLens: Organ-Specific Representation Learning for CT Foundation Models

提出器官特异性表征学习框架OrganLens，共享CT编码器即可生成11个器官表征，心脏任务AUROC由0.917升至0.953。

[阅读原文](https://arxiv.org/abs/2607.25164)

## 内容

arXiv:2607.25164v2 Announce Type: replace
Abstract: A CT examination captures multiple organs, but many biomedical questions concern abnormalities, prognosis, or longitudinal change in a specific organ. These questions require a separate representation for each organ within the same CT volume. Existing CT foundation models commonly produce a single volume-level representation, while recent anatomy-aware methods either encode pre-separated organ volumes or explicitly disentangle images into organ token groups. The former may remove clinically relevant surrounding context, while the latter does not condition a shared encoder on a selected organ before its features are formed. We introduce OrganLens for organ-specific representation learning through self-supervision. An organ identity conditions a shared CT encoder, while organ-specific distillation and anatomy-mask supervision shape features for anatomy-weighted pooling into organ-specific representations. At inference, the shared model produces 11 organ-specific representations without external segmentation masks. We evaluate OrganLens on CT-RATE, RAD-ChestCT, INSPECT, and NLST across diverse acquisitions and downstream evaluations. Relative to the strongest baseline, heart representations raise CT-RATE cardiomegaly AUROC from 0.917 to 0.953, while lung representations improve the Harrell C-index for NLST lung-cancer, respiratory, and COPD mortality by 0.003, 0.035, and 0.030. The global representation reaches INSPECT Recall@10 of 33.09% and 32.04% for text-to-image and image-to-text retrieval. Across organ-related tasks, anatomically matched representations provide stronger task-relevant signal, while the global representation retains broad utility. OrganLens offers a scalable approach to organ-specific CT representation learning with a shared encoder. It provides the medical research community with a framework for studying organ-specific disease across cohorts and clinical endpoints.
