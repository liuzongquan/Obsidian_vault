---
title: "Exploring Diffusion Transformers for Cross-Modal Augmentation in Multimodal Brain State Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.11341"
tags: ["CoMA-DiT", "脑状态解码", "跨模态增强"]
---

# Exploring Diffusion Transformers for Cross-Modal Augmentation in Multimodal Brain State Decoding

提出CoMA-DiT双向跨模态扩散Transformer做潜在增强，在听觉注意与情绪识别上分别提升4.28和6.70个百分点。

[阅读原文](https://arxiv.org/abs/2609.11341)

## 内容

arXiv:2609.11341v2 Announce Type: replace
Abstract: Multimodal brain state decoding has largely focused on fusing paired modalities for prediction, but has rarely explored how their correspondence can be further exploited to enrich training data and improve multimodal representation learning. To address this gap, we propose CoMA-DiT, a bidirectional cross-modal Diffusion Transformer for latent augmentation that treats paired modalities as sources of mutual generative supervision rather than merely as inputs to be fused. CoMA-DiT conditions velocity prediction on the paired modality through cross-modal attention and uses the shared hidden representation to construct reliability-gated residual augmentations. Experiments on multimodal auditory attention decoding and emotion recognition showed that CoMA-DiT consistently outperformed more than 20 representative baselines, achieving absolute gains of 4.28 and 6.70 percentage points in accuracy and macro-F1 over the no-augmentation baseline, respectively. Extensive ablation, sensitivity, visualization, and interpretability analyses further demonstrated its robustness, generalizability, and ability to capture functionally relevant cross-modal interactions. These findings support a broader view of multimodal learning: Paired modalities can serve not only as inputs for fusion but also as supervision sources that augment one another.
