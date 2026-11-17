---
title: "BioSync: Transformer Fusion for a Multimodal Wearable Digital Biomarker"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.04504"
tags: ["BioSync", "可穿戴", "多模态融合"]
---

# BioSync: Transformer Fusion for a Multimodal Wearable Digital Biomarker

提出仅1119参数的可穿戴跨模态Transformer融合模型，跨11种生理场景最差遗憾最小。

[阅读原文](https://arxiv.org/abs/2609.04504)

## 内容

arXiv:2609.04504v2 Announce Type: replace
Abstract: Multimodal wearable digital biomarkers must handle heterogeneous physiological signals, missing or corrupted sensor streams, and strict on-device memory budgets. We present BioSync, a compact transformer-based cross-modal fusion architecture (1,119 parameters; 4.6 kB in FP32 and 1.3 kB with INT8 weight quantization) designed for continuous wearable deployment. Across 11 synthetic physiological regimes and five real-world datasets (RESILIENT, AI-READI, WESAD, a stress-resilience HCI dataset, and PADS; N = 15 to 469), we evaluate BioSync alongside a quality-gated variant, a capacity-routed mixture, and classical and neural baselines. BioSync achieves the smallest worst-case regret across regimes (0.034 versus 0.048-0.107 for baselines) while remaining competitive on real-world wearable benchmarks. We also report mixed real-data findings for quality gating, test-time token masking, and capacity-routing weights, providing an empirical characterization of where compact transformer fusion helps and where simple baselines remain strong.
