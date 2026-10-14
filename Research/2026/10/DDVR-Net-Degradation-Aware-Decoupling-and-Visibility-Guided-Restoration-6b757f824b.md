---
title: "DDVR-Net: Degradation-Aware Decoupling and Visibility-Guided Restoration for Historical Document Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16956"
tags: ["DDVR-Net", "历史文档识别", "低资源语言"]
---

# DDVR-Net: Degradation-Aware Decoupling and Visibility-Guided Restoration for Historical Document Recognition

提出DDVR-Net退化感知解耦与可见性引导修复，构建藏蒙维17.8万文档对基准。

[阅读原文](https://arxiv.org/abs/2610.16956)

## 内容

arXiv:2610.16956v1 Announce Type: new
Abstract: Historical document analysis is crucial for cultural heritage preservation and low-resource language digitization. However, real historical documents often suffer from severe degradation, such as ink erosion and structural damage, causing mixed-visibility character sequences. Conventional OCR systems struggle in such evidence-limited scenarios, while contextual language models may over-correct visually clear characters. To address these challenges, we propose DDVR-Net, a degradation-aware decoupling and visibility-guided restoration framework for historical document recognition. DDVR-Net decouples intrinsic glyph structures from physical corruption at the feature level and predicts local visibility to estimate character reliability. A contextual decoder is selectively activated through a visibility-guided gate, restoring degraded characters while preserving clear visual recognition. Furthermore, we construct a low-resource multilingual benchmark covering Tibetan, Mongolian, and Uyghur scripts with 187000 document pairs, combining large-scale synthetic data and progressive training with real-world annotations to reduce the synthetic-to-real gap. Extensive experiments demonstrate that DDVR-Net consistently outperforms existing methods across three languages and diverse reading orders, providing an effective framework and benchmark for low-resource historical document recognition. Code and Benchmark: https://github.com/Shajiu/DDVR-Net
