---
title: "OWA-LAD: Open-World Agentic Component Modeling for Training-Free Logical Anomaly Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04956"
tags: ["逻辑异常检测", "开放世界", "MVTec LOCO"]
---

# OWA-LAD: Open-World Agentic Component Modeling for Training-Free Logical Anomaly Detection

OWA-LAD以智能体方式自动发现部件并构建掩码，实现免训练逻辑与结构异常检测，VID-AD达90.52% AUROC。

[阅读原文](https://arxiv.org/abs/2612.04956)

## 内容

arXiv:2612.04956v1 Announce Type: new
Abstract: Industrial anomaly detection requires identifying both structural defects and violations of product composition. Existing component-aware methods often rely on predefined vocabularies, mask annotations, or product-specific rules, hindering adaptation to new products. We propose OWA-LAD, an agentic open-world framework for training-free logical and structural anomaly detection. Given normal images of a new product, OWA-LAD autonomously discovers semantically meaningful fine-grained components and constructs pixel-level masks. Closed-loop self-refinement combines semantic verification with generative visual grounding to obtain reliable seeds, while video-based cross-image mask propagation builds reusable frozen reference queues. Component-aware anomaly modeling then combines appearance, quantity, and spatial occupancy, without training neural networks on target data or invoking MLLMs at test time. On MVTec LOCO AD, OWA-LAD outperforms state-of-the-art training-free methods in logical anomaly detection. Results on MVTec AD and VisA further show that this capability is achieved while retaining competitive performance on conventional structural anomalies. On the logical anomaly benchmark VID-AD, it achieves 90.52% mean image-level AUROC and ranks first under all five capture conditions. The code will be made publicly available.
