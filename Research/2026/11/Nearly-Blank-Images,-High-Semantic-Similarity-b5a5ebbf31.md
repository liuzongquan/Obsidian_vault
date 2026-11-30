---
title: "Nearly Blank Images, High Semantic Similarity"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.32835"
tags: ["SPOOK", "嵌入相似度", "检索安全"]
---

# Nearly Blank Images, High Semantic Similarity

提出SPOOK在空白画布扰动不足1%像素，即在CLIP等编码器上取得高于真实图像的目标相似度。

[阅读原文](https://arxiv.org/abs/2610.32835)

## 内容

arXiv:2610.32835v2 Announce Type: replace-cross
Abstract: Image retrieval systems operate under the critical assumption that high embedding similarity indicates semantic alignment. Prior work showed that sparse pixel edits to natural images can break this assumption. We demonstrate a more fundamental vulnerability: breaking semantic alignment requires no natural image structure at all. We introduce SPOOK, a score-based black-box method that steers a blank canvas toward a target text or image prototype embedding by greedily perturbing random pixels. Although SPOOKs alter fewer than 1\% of pixel channels on average, they attain higher cosine similarity to their targets than paired real images, outranking genuine visual content across language-aligned, self-supervised, and biomedical encoders. Interpolation-based analysis reveals that SPOOKs occupy isolated off-manifold pockets that are distinct from natural image trajectories. SPOOKs achieve top-1 target retrieval rates of 94.1\% and 87.6\% against CLIP on ImageNet and Flickr30k, and 85.8\% against DINOv3 on ImageNet. Against BiomedCLIP, canvases with no recognizable anatomy beat real radiology images in similarity to their own clinical reports on IU/Open-i (0.51 vs. 0.41 mean cosine). Without additional optimization, the SPOOKs also crowd out genuine images in galleries with 1.28 million items. These findings expose a core flaw in similarity-based retrieval: content-free inputs can displace genuine visual evidence, posing severe reliability and security risks to downstream multimodal and vision-only systems.
