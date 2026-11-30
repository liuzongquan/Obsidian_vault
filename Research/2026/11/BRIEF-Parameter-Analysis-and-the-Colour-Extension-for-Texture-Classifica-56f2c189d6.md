---
title: "BRIEF Parameter Analysis and the Colour Extension for Texture Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36688"
tags: ["BRIEF", "纹理分类", "C-BRIEF"]
---

# BRIEF Parameter Analysis and the Colour Extension for Texture Classification

系统分析BRIEF在纹理分类中的参数行为，并提出融合颜色信息的C-BRIEF轻量描述子。

[阅读原文](https://arxiv.org/abs/2611.36688)

## 内容

arXiv:2611.36688v1 Announce Type: new
Abstract: BRIEF is widely used in image matching and related fields. In this paper, we systematically analyse and adapt BRIEF for texture classification. BRIEF can be seen as a generalised version of Local Binary Pattern, which has achieved remarkable performance in texture classification. Based on this observation, we analyse the behaviour or BRIEF in the texture classification problem. We found that, for a fixed patch size, BRIEF achieves better classification results when the intensity tests are overloaded.
We also propose a colour extension of BRIEF, C-BRIEF. It captures texture and colour information at the same time but with a shorter histogram length than other descriptors. It achieves competitive results with FV-CNN, as shown on RoTeB. It achieved the best classification score in the CUReT, KTH-TIPS2-b, and Outex\_TC12 datasets. At the same time, it is a quick and lightweight descriptor.
