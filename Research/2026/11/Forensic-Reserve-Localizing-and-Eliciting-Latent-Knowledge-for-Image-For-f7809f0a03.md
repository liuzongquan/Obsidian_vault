---
title: "Forensic Reserve: Localizing and Eliciting Latent Knowledge for Image Forgery Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.08639"
tags: ["伪造检测", "取证知识", "适配器微调"]
---

# Forensic Reserve: Localizing and Eliciting Latent Knowledge for Image Forgery Detection

提出RGE框架，定位预训练模型中稀疏取证成分并以其构造子空间约束轻量适配器进行伪造检测。

[阅读原文](https://arxiv.org/abs/2610.08639)

## 内容

arXiv:2610.08639v2 Announce Type: replace
Abstract: As generated images become increasingly realistic, reliable forgery detection is essential for maintaining trust in visual information. However, existing methods primarily rely on task-specific supervision to adapt Vision Foundation Model representations, without fully exploiting internal forensic knowledge to guide detection. To address this limitation, we propose Reserve-Guided Elicitation (RGE), a framework that treats sparse, origin-sensitive internal components in pretrained models as a forensic reserve and translates their localization into structural constraints for lightweight adaptation. Specifically, we first use the Forensic Lens (F-lens) to decompose activations across layers and token groups into independent components and globally screen them by their response differences between real and fake images, identifying reserve sites and directions. Next, we map the selected directions back to hidden-state space to construct fixed reserve subspaces and insert a Forensic Reserve Adapter (FRA) at each identified site. Finally, with the backbone parameters, previously fitted reference classifier, and subspace bases fixed, we train only the FRA coefficient maps to generate input-dependent residual updates constrained to the corresponding subspaces, strengthening existing forensic responses. Using 5,000 labeled training images and a trainable parameter budget below 0.2% of the backbone, RGE achieves competitive performance across three detection benchmarks without target-benchmark adaptation. Furthermore, RGE consistently improves over the corresponding frozen detectors across eight encoders spanning self-supervised and vision-language pretraining, eliciting a latent forensic capacity broadly shared across pretrained vision models.
