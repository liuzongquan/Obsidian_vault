---
title: "From Activation to Intervention: Interpreting Sparse Visual Features through Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05522"
tags: ["RecSAEI", "稀疏自编码器", "视觉可解释"]
---

# From Activation to Intervention: Interpreting Sparse Visual Features through Reconstruction

提出RecSAEI，通过干预SAE解码方向并重建视觉输出，消歧稀疏视觉特征语义。

[阅读原文](https://arxiv.org/abs/2611.05522)

## 内容

arXiv:2611.05522v1 Announce Type: new
Abstract: Sparse autoencoders (SAEs) decompose visual representations into individual features, offering a promising basis for explaining model behavior. Interpreting these features typically relies on images or pixel regions that most strongly activate them. However, this evidence becomes ambiguous when multiple features with different semantics frequently activate in the same locations, such as texture and color in the same patterns. We propose Reconstructive SAE Intervention (RecSAEI), a framework that shifts feature explanation from passive observation to active visual reconstruction. By intervening on representations along SAE decoder directions and reconstructing the visual output, we provide direct evidence of a feature's semantic meaning. We demonstrate that our method successfully disambiguates feature meanings across multiple datasets and vision encoders. Furthermore, our framework grounds [CLS] SAE interventions in a sparse set of patch SAE decoder directions. Beyond stable target response, this attribution also exposes the compositional relationship between elementary visual patterns and high-level semantics. Our results advocate for intervention reconstruction as an essential complementary signal for explaining neural networks.
