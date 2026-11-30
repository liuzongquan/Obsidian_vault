---
title: "spora: A Unified Multimodal Dataset and Platform for Spatial Proteomics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.24002"
tags: ["spora", "空间蛋白质组", "多模态数据集"]
---

# spora: A Unified Multimodal Dataset and Platform for Spatial Proteomics

发布大规模空间蛋白质组数据集spora，含35个队列5477名患者的13546张标准化多重图像，并提供统一IO接口与12队列基准。

[阅读原文](https://arxiv.org/abs/2610.24002)

## 内容

arXiv:2610.24002v2 Announce Type: replace-cross
Abstract: Spatial proteomics (SP) captures the molecular composition and spatial organization of tissues at single-cell resolution, opening a direct view of the cellular ecosystems that drive disease. Protein panels, acquisition platforms, and tissue contexts differ from one cohort to the next, and a coherent picture of tissue biology can only emerge from models trained to bridge this heterogeneity. Foundation models offer the natural path forward, but their training depends on large, harmonized corpora that span platforms, panels, and cohorts. No public resource currently approaches that scale; available data sit in small, narrowly scoped releases with incompatible formats and conventions. We present $\texttt{spora}$, a large-scale multimodal SP dataset of 13,546 standardized multiplex images from 5,477 patients across 35 cohorts and five major SP technologies. Curated with biomedical experts, $\texttt{spora}$ provides model training-ready formats together with cell and tissue segmentations, structured clinical metadata, and, where available, paired H&E enabling the training of virtual staining models. It is complemented by $\texttt{spora [io]}$, a unified interface for tiling, sampling, and standardization across all cohorts and modalities, and $\texttt{spora [bench]}$, a benchmark suite spanning cell phenotyping, diagnostic and therapeutic prediction as well as virtual staining tasks across twelve cohorts that places current SP foundation models on common ground against task specific baselines.
