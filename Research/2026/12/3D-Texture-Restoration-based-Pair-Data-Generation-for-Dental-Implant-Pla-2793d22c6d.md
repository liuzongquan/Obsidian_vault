---
title: "3D Texture Restoration based Pair-Data Generation for Dental Implant Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01256"
tags: ["ImplantAtlas", "牙种植", "3D纹理修复"]
---

# 3D Texture Restoration based Pair-Data Generation for Dental Implant Planning

提出种植体移除范式，用3D潜扩散网络UnImplant恢复术后CBCT种植位点纹理以生成训练对，并发布多中心ImplantAtlas数据集。

[阅读原文](https://arxiv.org/abs/2612.01256)

## 内容

arXiv:2612.01256v1 Announce Type: new
Abstract: Implants are absent from preoperative cone-beam computed tomography (CBCT), and commercial planning software often restricts access to planned implant coordinates. To obtain training labels, registration-based methods align paired scans and transfer the positions of visible implants from postoperative to preoperative CBCT. This requires paired acquisitions and makes the labels sensitive to registration errors. Registration-free masking retains the postoperative labels but obscures local anatomy relevant to planning. In this paper, we propose an implant-removal paradigm that uses 3D texture restoration to generate image--label training pairs without paired-scan registration. Each pair consists of a postoperative CBCT scan restored at the implant site and its original implant-position annotation in the same coordinate system. To realize this paradigm, we develop UnImplant, a 3D latent diffusion restoration network. Dual-context conditioning (DCC) guides latent generation with local and target-occluded whole-jaw features. A known-region anchored decoder (KAD) complements this conditioning by directly injecting observed tissue features as multiscale volumetric residuals during image reconstruction, improving texture consistency and boundary continuity. The restored postoperative scans are used to train downstream networks, which are evaluated directly on real preoperative CBCT. We also introduce and will publicly release ImplantAtlas, the first public multi-center CBCT dataset for dental implant planning, comprising 2,566 scans from three clinical centers. Extensive experiments on ImplantAtlas demonstrate the effectiveness of our implant-removal paradigm and highlight its potential for dental implant planning.
