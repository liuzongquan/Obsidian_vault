---
title: "LayersAsFrames: Image Layer Decomposition as Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06004"
tags: ["LayersAsFrames", "图层分解", "视频生成先验"]
---

# LayersAsFrames: Image Layer Decomposition as Video Generation

将图像图层分解重构为图像到视频生成任务，复用冻结RGB视频自编码器，仅用19.3K公开设计数据LoRA训练，在Crello等基准领先且比Qwen-Image-Layered快4.2-7.8倍。

[阅读原文](https://arxiv.org/abs/2612.06004)

## 内容

arXiv:2612.06004v1 Announce Type: new
Abstract: Image layer decomposition unlocks fine-grained editability from flattened visuals by recovering an ordered stack of editable RGBA layers. Existing generative methods achieve this by heavily retrofitting image diffusion models with dedicated RGBA autoencoders, custom layer-axis modifications, and large proprietary datasets. Instead, we uncover a simpler, more natural foundation in pretrained image-to-video (I2V) diffusion models, whose innate priors for occlusion, amodal completion, and variable-length sequence generation align directly with layer decomposition. LayersAsFrames reformulates layer decomposition as I2V generation, treating the input composite as the first frame and its depth-ordered layers as subsequent frames. To preserve frozen RGB video autoencoders without modification, we render each RGBA layer over black and white backgrounds, recovering color and transparency analytically without training a dedicated RGBA autoencoder. We train using LoRA on only 19.3K public Crello designs across Wan2.2 and LTX-2.5 and achieve the best IoU@5 and lowest L1 on Crello (second only to proprietary LiWi at IoU@0), outperform all baselines in zero-shot IoU@0 on LICA and PrismLayersPro, and run 4.2-7.8x faster than Qwen-Image-Layered. On textile color separation, fine-tuning on only 150 artworks outperforms prior methods in L1 and PSNR.
