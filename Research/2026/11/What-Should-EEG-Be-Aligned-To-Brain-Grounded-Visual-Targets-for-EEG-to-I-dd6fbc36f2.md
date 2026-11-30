---
title: "What Should EEG Be Aligned To? Brain-Grounded Visual Targets for EEG-to-Image Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36960"
tags: ["ReTarget", "EEG解码", "视觉目标对齐"]
---

# What Should EEG Be Aligned To? Brain-Grounded Visual Targets for EEG-to-Image Retrieval

ReTarget结合手工视觉先验与EEG引导视觉适配，在THINGS-EEG受试者内检索达到94.77% top-1。

[阅读原文](https://arxiv.org/abs/2611.36960)

## 内容

arXiv:2611.36960v1 Announce Type: new
Abstract: Decoding images from EEG provides a window into human visual perception. Existing approaches commonly align EEG with features from pretrained vision models. However, these models are optimized for machine-oriented objectives, and their representations may not be optimal targets for EEG decoding. A comparison across eight vision models shows that decodability declines toward the final layers, where the machine-oriented objective acts most directly. Moreover, handcrafted descriptors, including Gabor filters, HOG, and color histograms, surprisingly achieve 76.4% top-1 accuracy in 200-way within-subject retrieval, showing that simple visual properties can support strong EEG decoding. Building on these observations, we propose ReTarget, a dual-branch framework that combines explicit visual priors with EEG-guided visual adaptation. The explicit branch aligns EEG with handcrafted descriptors, while the adaptation branch uses fixed EEG representations as anchors to adapt a deep vision encoder. On THINGS-EEG, ReTarget achieves 94.77% within-subject top-1 accuracy. Further analyses show that the gains from combining the two branches arise from complementary visual targets rather than more models, highlighting the importance of selecting and adapting visual representations for EEG decoding.
