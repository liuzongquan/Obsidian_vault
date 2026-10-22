---
title: "ROCOCO: Robust Outline Completion of Occluded Curvilinear Objects"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29177"
tags: ["ROCOCO", "轮廓补全", "遮挡"]
---

# ROCOCO: Robust Outline Completion of Occluded Curvilinear Objects

ROCOCO用流匹配加UNet掩码预测实现无先验遮挡掩码的曲线轮廓补全，仅用7.7M参数即大幅优于通用修复基线。

[阅读原文](https://arxiv.org/abs/2610.29177)

## 内容

arXiv:2610.29177v1 Announce Type: new
Abstract: We propose a learning-based generative model for completing curvilinear features under occlusion by environmental obstacles. To this end, we adopt a flow matching-based approach that supports the inpainting of occluded regions with the appropriate curvilinear features. To eliminate the reliance on privileged information about the occlusion a priori, we also train a UNet-based mask prediction model, which can identify regions for inpainting given only the occluded observation. The components of our approach are validated via experiments using procedurally-generated test cases, and the complete pipeline is validated using large public datasets for curvilinear objects. Against off-the-shelf inpainting baselines, ROCOCO is the strongest method by a wide margin when no occlusion mask is given, and is competitive with mask-supervised inpainting when one is, achieving best on full-image error and second only to LaMa on the occluded region, while using a completer of $7.7$M parameters against LaMa's $51$M and Stable Diffusion's $860$M.
