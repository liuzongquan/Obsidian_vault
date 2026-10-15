---
title: "What Makes a Latent Space Shared? Direct and Recoverable Compatibility in Motion VAEs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17376"
tags: ["共享潜空间", "运动VAE", "直接兼容性"]
---

# What Makes a Latent Space Shared? Direct and Recoverable Compatibility in Motion VAEs

在HumanML3D多模式运动VAE中证明共享主干并不保证潜坐标直接可互换，仅64对配对片段即可将原始Recall@1提到88.4-90.3%。

[阅读原文](https://arxiv.org/abs/2610.17376)

## 内容

arXiv:2610.17376v1 Announce Type: new
Abstract: A shared latent space is often assumed to make representations from different schemas directly interchangeable, yet sharing parameters, dimensionality, or a prior does not determine how corresponding instances are expressed in latent coordinates. We show that this assumption conflates recoverable correspondence, direct compatibility, and decoder reuse. In a controlled multi-schema motion VAE on HumanML3D, even identical inputs yield only $5.9$--$17.7\%$ raw Recall@1 and $0.221$--$0.484$ paired-token cosine, despite correspondence being almost perfectly recoverable after linear calibration. Cycle consistency strengthens recoverability but still leaves direct retrieval and token agreement near zero. In contrast, only $64$ paired clips raise raw Recall@1 to $88.4$--$90.3\%$ and token cosine to approximately $0.82$, making most post-hoc alignment unnecessary, although crossed decoding remains substantially worse than native reconstruction. We further find that reducing measured marginal discrepancy does not imply schema invariance. These results show that a shared backbone or prior does not ensure directly compatible latent coordinates, while limited paired correspondence can substantially improve direct compatibility in the tested setting.
