---
title: "Weight-space programming and mechanistic interpretability for model editing in particle physics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27079"
tags: ["权重空间编程", "稀疏自编码器", "粒子物理"]
---

# Weight-space programming and mechanistic interpretability for model editing in particle physics

用稀疏自编码器定位与语言模型智能体直接编辑权重，去除粒子物理基础模型的红外安全性缺陷且改动参数极少。

[阅读原文](https://arxiv.org/abs/2611.27079)

## 内容

arXiv:2611.27079v1 Announce Type: cross
Abstract: We demonstrate that weight-space programming and edits guided by sparse autoencoders can remove unwanted aspects of a particle-physics foundation model through direct edits to its weights. In a foundation model trained on jets, we observe that adding a single soft neutral particle causes large changes in jet classification, violating infrared safety. We locate the responsible attention heads with mechanistic analysis and trace the flaw's origin to pretraining on datasets with different reconstruction thresholds. We then propose two targeted approaches to repair the flaw: by removing three latent directions identified with sparse autoencoders, and by letting language-model agents edit the weights directly, without gradients and with only 50 queries to the model. Both their edits individually remove almost the entire flaw and leave the rest of the model's response nearly unchanged. Compared to fine-tuning, both methods change far fewer parameters. Although built only on $W$ and QCD jets, the edits carry over to all signal classes, the pretrained generator, and a newly trained regression head.
