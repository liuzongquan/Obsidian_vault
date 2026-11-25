---
title: "Modern Self-Supervised Vision Transformers Are Pareidolic"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31238"
tags: ["Pareidolia", "DINOv3", "自监督ViT"]
---

# Modern Self-Supervised Vision Transformers Are Pareidolic

论文发现 DINOv2/v3 特征存在“空想性”子空间并阻碍物体涌现，提出免训练校准 PSC 显著提分。

[阅读原文](https://arxiv.org/abs/2611.31238)

## 内容

arXiv:2611.31238v2 Announce Type: replace
Abstract: In human perception, pareidolia is the tendency to perceive a meaningful pattern, such as a face, in a random or ambiguous stimulus. We find a similar phenomenon in modern self-supervised Vision Transformers (ViTs): on white noise, which contains neither objects nor spatial structure, a few directions of their features still form spatially coherent patterns across the patches, imposed by the features themselves. We call this behavior pareidolia, and the span of these directions the pareidolic subspace. On natural images, it holds most of the feature variance in DINOv2 and DINOv3 but little in DINO. This excess explains why DINOv2 and DINOv3, despite stronger dense features, fall far behind DINO in object emergence, the hallmark ability of self-supervised ViTs to identify the patches of an object on their own. Our experiments further show that scaling down their pareidolic subspaces steadily restores their ability to discover objects, so their object emergence is hindered rather than lost. These findings naturally lead to a training-free calibration: Pareidolic Subspace Calibration (PSC) measures the pareidolic subspace only on a noise input and then calibrates the features of natural inputs by scaling its directions down to the variance level of the remaining directions. Across diverse object emergence tasks, PSC improves DINOv2 and DINOv3 by up to 31.7 CorLoc on object discovery, 30.2 maxF on saliency detection and 59.9~$\mathcal{J}$ on video object segmentation. To identify the cause of pareidolia, we trace it block by block and find that it forms in the middle blocks of every self-supervised model we examine but stays strong to the last block only in models trained with a patch-level loss; controlled training confirms that an image-level loss alone lets it fade.
