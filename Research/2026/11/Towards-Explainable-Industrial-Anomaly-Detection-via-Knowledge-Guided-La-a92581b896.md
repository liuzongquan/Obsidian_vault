---
title: "Towards Explainable Industrial Anomaly Detection via Knowledge-Guided Latent Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.09850"
tags: ["Reason-IAD", "工业异常检测", "潜在推理"]
---

# Towards Explainable Industrial Anomaly Detection via Knowledge-Guided Latent Reasoning

提出知识引导的动态潜在推理框架Reason-IAD，结合检索增强知识与熵奖励，提升可解释工业异常检测。

[阅读原文](https://arxiv.org/abs/2602.09850)

## 内容

arXiv:2602.09850v5 Announce Type: replace
Abstract: Industrial anomaly detection demands precise reasoning over fine-grained defect patterns. However, existing multimodal large language models (MLLMs), pretrained on general-domain data, often struggle to capture category-specific anomalies, thereby limiting both detection accuracy and interpretability. To address these limitations, we propose Reason-IAD, a knowledge-guided dynamic latent reasoning framework for explainable industrial anomaly detection. Reason-IAD comprises two core components. First, a retrieval-augmented knowledge module incorporates category-specific textual descriptions into the model input, enabling context-aware reasoning over domain-specific defects. Second, an entropy-driven latent reasoning mechanism conducts iterative exploration within a compact latent space using optimizable latent think tokens, guided by an entropy-based reward that encourages confident and stable predictions. Furthermore, a dynamic visual injection strategy selectively incorporates the most informative image patches into the latent sequence, directing the reasoning process toward regions critical for anomaly detection. Extensive experimental results demonstrate that Reason-IAD consistently outperforms state-of-the-art methods across multiple tasks. The code will be publicly available at https://github.com/chenpeng052/Reason-IAD.
