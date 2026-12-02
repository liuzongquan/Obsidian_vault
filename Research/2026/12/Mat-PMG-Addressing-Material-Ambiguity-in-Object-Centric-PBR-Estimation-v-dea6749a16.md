---
title: "Mat-PMG: Addressing Material Ambiguity in Object-Centric PBR Estimation via Part-aware Multimodal Guidance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01532"
tags: ["Mat-PMG", "PBR估计", "材质"]
---

# Mat-PMG: Addressing Material Ambiguity in Object-Centric PBR Estimation via Part-aware Multimodal Guidance

提出Mat-PMG框架，用材质感知分割与掩码交叉注意力适配器注入部件级多模态先验，缓解物体中心PBR估计中的金属度与粗糙度歧义。

[阅读原文](https://arxiv.org/abs/2612.01532)

## 内容

arXiv:2612.01532v1 Announce Type: new
Abstract: While Stable Diffusion (SD) based object-centric PBR estimation excels at albedo prediction, it often struggles on Metallic and Roughness (MR) properties. This stems from a domain gap: unlike high-frequency albedo textures, MR properties are typically ``part-wise low-frequency'', remaining mostly spatially uniform across macroscopically physically homogeneous regions. To explicitly model this characteristic and mitigate material ambiguity, we propose Mat-PMG, a framework that injects part-aware multimodal ``common sense'' priors from Large Pre-trained Models (LPMs). To realize this, we introduce two critical modules. First, accurate part-wise prior extraction requires isolating single-material regions to mitigate ``prior pollution''. To achieve this, we introduce BM-SAM, a bottom-up material-aware segmentation strategy. Second, for effective prior injection, we design the PP-Adapter, a computationally efficient module utilizing masked cross-attention to seamlessly bind these part-level physical priors and global contexts into the diffusion backbone. Extensive experiments demonstrate that Mat-PMG favorably reduces physical misidentifications, achieving highly competitive performance in MR estimation. Code is made public at https://github.com/SerCharles/Mat-PMG.
