---
title: "Proxy-Manifold-Guided Denoising for Training-Free Adaptation of VLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36237"
tags: ["ProMD", "无训练适配", "代理流形"]
---

# Proxy-Manifold-Guided Denoising for Training-Free Adaptation of VLMs

提出ProMD免训练方法，用代理流形去噪零样本logits，提升CLIP准确率约7个点。

[阅读原文](https://arxiv.org/abs/2611.36237)

## 内容

arXiv:2611.36237v1 Announce Type: cross
Abstract: In spite of its name, source-free domain adaptation (SFDA) is not entirely source-free. Although source data remains inaccessible during adaptation, existing methods require a task-specific source-trained model. Recent SFDA approaches increasingly employ VLMs to guide adaptation. Despite outperforming conventional approaches, VLM-guided methods exhibit limited variation in target-domain accuracy across various source-domain initializations. This motivates improving the VLM guidance and raises the question: can VLM predictions that are refined independently of a task-specific source model provide more effective supervision for vision classifier adaptation? We frame this perspective as source-independent domain adaptation (SIDA), a unifying taxonomy which advocates decoupling transductive prediction refinement of foundation models (FMs) from downstream classifier training. Building on this, we propose Proxy-Manifold-Guided Denoising (ProMD), a training-free adaptation approach for VLMs. ProMD denoises zero-shot logits using nearest-neighbor consensus on a proxy manifold. To address errors remaining after denoising occurred, ProMD optionally queries a frozen LVLM over a sample's top-5 classes. Across 14 datasets, ProMD improves CLIP ViT-B zero-shot accuracy by $\sim$7 pp, while ProMD+ improves SOTA-refined accuracy by $\sim$2.5-3.5 pp, demonstrating benefits beyond zero-shot refinement. Within SIDA, ProMD's pseudo-labels enable separately trained classifiers to outperform SFDA methods by $\sim$3 pp without task-specific source training.
