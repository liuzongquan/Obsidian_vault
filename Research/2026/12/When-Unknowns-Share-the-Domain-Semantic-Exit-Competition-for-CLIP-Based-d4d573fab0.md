---
title: "When Unknowns Share the Domain: Semantic Exit Competition for CLIP-Based Open-Set Test-Time Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05068"
tags: ["SECO", "开放集适应", "CLIP"]
---

# When Unknowns Share the Domain: Semantic Exit Competition for CLIP-Based Open-Set Test-Time Adaptation

提出语义退出竞争SECO框架，在11个同数据集基准上取得65.01% HOS与82.96% AUROC的平均最优表现。

[阅读原文](https://arxiv.org/abs/2612.05068)

## 内容

arXiv:2612.05068v1 Announce Type: cross
Abstract: Open-set test-time adaptation requires a model to recognize known classes, reject unknown samples, and reliably adapt online to an unlabeled test stream. Existing CLIP-based OS-TTA methods are typically evaluated using cross-dataset unknown samples, where dataset-specific differences may provide shortcuts for rejection and thus hinder adequate assessment of task-relevant unknown classes that are semantically close to known ones. To address this limitation, we establish a within-dataset OS-TTA evaluation protocol on 11 benchmarks widely used in CLIP-based TTA. Our experiments show that semantically related unknown samples can strongly align with known-class text prototypes, leading to high known-class confidence and potentially contaminating subsequent online adaptation. We therefore propose Semantic Exit Competition (SECO), a framework that complements the known label space with task-relevant semantic exits and lets them compete with known-class explanations. Its Retention--Risk Competition (RRC) module jointly measures global known-space retention and local attraction to the most competitive semantic exits, producing an instance-wise open-set decision. The Selective Residual Memory Correction (RMC) module further maintains reliable known and unknown visual memories, filters ambiguous samples during memory admission, and contrasts their support to recalibrate subsequent predictions using only previously observed test samples. SECO keeps all CLIP parameters frozen and requires no target annotations or parameter updates. Across the 11 within-dataset benchmarks, it achieves the best average performance of 65.01% HOS and 82.96% AUROC, while remaining highly competitive under a conventional cross-dataset protocol.
