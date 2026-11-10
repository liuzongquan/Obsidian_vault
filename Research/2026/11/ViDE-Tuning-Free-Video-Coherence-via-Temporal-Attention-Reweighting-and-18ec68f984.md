---
title: "ViDE: Tuning-Free Video Coherence via Temporal Attention Reweighting and Prompt Blending"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2412.17254"
tags: ["ViDE", "视频生成", "时序注意力"]
---

# ViDE: Tuning-Free Video Coherence via Temporal Attention Reweighting and Prompt Blending

ViDE用短时傅里叶变换重加权时序注意力并混合同步提示，缓解长视频多提示生成不一致。

[阅读原文](https://arxiv.org/abs/2412.17254)

## 内容

arXiv:2412.17254v3 Announce Type: replace-cross
Abstract: Despite the substantial progress in long video generation, multi-prompt synthesis often encounters inconsistencies resulting from the training-inference gap caused by length extension techniques and coarse prompt interpolation. To overcome these issues, we propose the Video Diffusion with hidden states Editing (ViDE) framework, which consists of two key components. The first is the Time-frequency based Temporal Attention Reweighting (TiTAR) algorithm, which leverages the relationship between inconsistencies and diagonal elements of temporal attention. By reweighting the attention scores via the Discrete Short-Time Fourier Transform (DSTFT), TiTAR effectively reduces frame inconsistencies, a capability further corroborated by a Fourier-based analysis. The second component, PromptBlend, reduces inconsistencies in multi-prompt settings through fine-grained prompt alignment and adaptive interpolation, enabling smooth semantic transitions. Extensive experiments demonstrate the effectiveness of ViDE, demonstrating consistent and significant improvements over multiple baselines.
