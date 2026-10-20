---
title: "Language steering in latent space to mitigate unintended code-switching"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.13849"
tags: ["语码转换", "潜空间引导", "PCA"]
---

# Language steering in latent space to mitigate unintended code-switching

论文提出潜空间语言引导方法，用平行语料 PCA 方向调控 embedding，语码转换指数下降 63–99%。

[阅读原文](https://arxiv.org/abs/2510.13849)

## 内容

arXiv:2510.13849v5 Announce Type: replace
Abstract: Multilingual Large Language Models (LLMs) often exhibit hallucinations such as unintended code-switching, reducing reliability in downstream tasks. We propose latent-space language steering, a lightweight inference-time method that identifies language directions via Principal Component Analysis (PCA) on parallel translations and steers token embeddings along these axes to control language identity. Our approach mitigates code-switching (reduced next-token distributional divergence by up to 55\%, reduced Code-Switching Index by 63--99\%) while preserving broad semantic direction with negligible computational overhead and requires only minimal parallel data for calibration. Additionally, we evaluate language classification using a single principal component (96-100\% accuracy) and further analyze the layer-wise evolution of language representations.
