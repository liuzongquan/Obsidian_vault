---
title: "AIR: Rethinking Image-Text Offset Alignment in Multimodal Contrastive Representation Space"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.10895"
tags: ["AIR", "图文偏移", "对比表示"]
---

# AIR: Rethinking Image-Text Offset Alignment in Multimodal Contrastive Representation Space

系统检验多模态对比表示中的图文偏移对齐假设，发现失配与概念距离正相关并提出AIR修正。

[阅读原文](https://arxiv.org/abs/2506.10895)

## 内容

arXiv:2506.10895v2 Announce Type: replace-cross
Abstract: Image-text offset alignment, which refers to the consistency between visual transformation directions and their corresponding textual transformation directions, has become an important relational property in multimodal contrastive representation spaces such as CLIP and SigLIP. This property plays a central role in text-driven visual transformation tasks, including generative model domain adaptation and text-guided object-centric image editing, where textual offsets are used to guide visual transformations. These methods fundamentally rely on the assumption that image and text offsets are well aligned, such that textual transformation directions can provide reliable guidance for corresponding visual transformations. However, the validity of this alignment assumption has not been systematically examined. In this work, we question this foundational assumption by conducting a comprehensive empirical analysis of image-text offset alignment in multimodal contrastive representation space. Our findings reveal not only noticeable offset misalignment but also a meaningful positive correlation between image-text offset misalignment and semantic concept distance across six large datasets and eight contrastive vision-language models. Based on this discovery, we propose Adaptation with Iterative Refinement (AIR), a method that iteratively refines text offsets through anchor sampling and our proposed concept description learning to mitigate the downstream effect of image-text offset misalignment and improve guidance accuracy. Comprehensive experiments on zero-shot generative model domain adaptation and text-guided object-centric image editing across 40 setups, including qualitative, quantitative, and user studies, consistently show that AIR enables state-of-the-art performance in these tasks.
