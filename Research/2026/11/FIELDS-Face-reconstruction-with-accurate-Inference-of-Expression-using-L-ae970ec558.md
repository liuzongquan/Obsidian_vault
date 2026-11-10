---
title: "FIELDS: Face reconstruction with accurate Inference of Expression using Learning with Direct Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.21245"
tags: ["FIELDS", "3D人脸", "表情重建"]
---

# FIELDS: Face reconstruction with accurate Inference of Expression using Learning with Direct Supervision

提出FIELDS，用扫描表情锚定与参数空间情绪损失约束FLAME参数，提升单目3D人脸表情重建。

[阅读原文](https://arxiv.org/abs/2511.21245)

## 内容

arXiv:2511.21245v4 Announce Type: replace
Abstract: Monocular 3D face reconstruction estimates the parameters of a 3D morphable face model (3DMM) from a single image, providing an explicit geometric representation for facial expression analysis. Owing to the scarcity of paired 2D images and 3D facial meshes, most methods are trained in a self-supervised manner by rendering the predicted face and minimizing image-level reconstruction losses, such as photometric and landmark errors, against the input image. However, these losses enforce visual alignment but do not ensure that the predicted parameters preserve affective information. Recent methods add image-level emotion consistency loss, but it can be satisfied by exaggerating facial deformations. To address these issues, we propose FIELDS (Face reconstruction with accurate Inference of Expression using Learning with Direct Supervision), which learns affect-informative expression representations in the FLAME parameter space. Specifically, FIELDS augments 2D self-supervised reconstruction with scan-derived expression anchoring and a parameter-space emotion loss. During training, scan-fitted targets directly constrain expression-related FLAME parameters to discourage exaggerated deformations, while a jointly trained emotion head uses discrete emotion and continuous valence--arousal annotations to make the predicted parameters informative for affect analysis. Experiments show that FIELDS improves affective utility from the predicted parameters in both within- and cross-dataset settings. Notably, it also achieves lower reconstruction errors overall and across most facial regions than the comparison baselines under both rigid and similarity alignment.
