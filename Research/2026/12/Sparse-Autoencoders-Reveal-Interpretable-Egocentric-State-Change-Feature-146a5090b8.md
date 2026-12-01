---
title: "Sparse Autoencoders Reveal Interpretable Egocentric State-Change Features in Frozen V-JEPA Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41299"
tags: ["稀疏自编码器", "V-JEPA", "状态变化"]
---

# Sparse Autoencoders Reveal Interpretable Egocentric State-Change Features in Frozen V-JEPA Representations

在冻结V-JEPA特征上训练Top-K稀疏自编码器，发现可线性解码的自我中心状态变化特征。

[阅读原文](https://arxiv.org/abs/2611.41299)

## 内容

arXiv:2611.41299v1 Announce Type: new
Abstract: Self-supervised video encoders produce transferable spatiotemporal representations, but their internal features remain difficult to inspect. We train a Top-$K$ sparse autoencoder (SAE) on frozen V-JEPA 2 token representations from 5,000 balanced clips sampled from Ego4D's Object State Change Classification benchmark. We evaluate the resulting sparse codes using linear probes and PNR-grounded qualitative analyses. SAE t32 achieves 0.751 AUROC and 0.682 balanced accuracy on one video-disjoint validation split, compared with 0.702 and 0.654 for the corresponding dense representation. Each token activates 32 of 16,384 latents, while 7.1% of latents fire at least once per clip on average. Among the ten highest positive PNR-window-contrast latents, five receive tentative recurring visual descriptions from five reviewed clips each, including hand-held object repositioning and hand-applied force. Peak-activation timing is only weakly associated with PNR location ($\max |\rho|=0.15$). These results suggest that sparse decomposition can preserve linearly decodable state-change information while surfacing candidate hand-object features for further auditing.
