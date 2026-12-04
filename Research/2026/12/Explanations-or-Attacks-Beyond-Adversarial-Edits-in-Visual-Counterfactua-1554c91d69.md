---
title: "Explanations or Attacks? Beyond Adversarial Edits in Visual Counterfactual Explanations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04682"
tags: ["SeeShift", "反事实解释", "扩散自编码器"]
---

# Explanations or Attacks? Beyond Adversarial Edits in Visual Counterfactual Explanations

指出部分反事实解释实为对抗扰动，提出在扩散自编码语义潜空间位移的SeeShift，在人类与胸片数据上更稳健。

[阅读原文](https://arxiv.org/abs/2612.04682)

## 内容

arXiv:2612.04682v1 Announce Type: cross
Abstract: Counterfactual explanations and adversarial examples address a similar question: what is the smallest change to an input that flips a classifier's decision? However, a key difference is that a useful explanation must convey a meaningful change recognizable beyond the explained classifier; otherwise, even a visually plausible counterfactual may be little more than an adversarial perturbation. To check if a counterfactual behaves like an adversarial edit, we introduce an evaluation protocol based on simple diagnostics, independent oracles, and robustness to image transformations, including diffusion purification. Our analysis shows that several state-of-the-art counterfactual methods behave more like adversarial attacks than useful explanations. We address this problem by proposing SeeShift, a method that learns to shift the semantic latent code of a diffusion autoencoder without directly optimizing pixels based on classifier gradients. The resulting edit is transferred to the original image as a localized residual, preserving content outside the edited region. Experiments on human (CelebA-HQ) and animal (AFHQ) faces, and on chest radiographs (NIH ChestX-ray14) show that SeeShift achieves higher oracle validity and robustness to image transformations than competing methods, while maintaining visual similarity to the input images. A blinded study with physicians further shows that SeeShift depicts the intended clinical changes more frequently and is preferred over competing explanations. Our findings demonstrate that classifier flips and pixel proximity alone are insufficient to establish the explanatory value of a counterfactual.
