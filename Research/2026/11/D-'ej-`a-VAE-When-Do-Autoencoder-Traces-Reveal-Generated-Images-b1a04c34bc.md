---
title: "D\\'ej\\`a VAE: When Do Autoencoder Traces Reveal Generated Images?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31036"
tags: ["Deja VAE", "生成图检测", "自编码器痕迹"]
---

# D\'ej\`a VAE: When Do Autoencoder Traces Reveal Generated Images?

分析自编码器痕迹检测生成图像，精确解码器在Synthbuster上以5%误报率捕获94-100%。

[阅读原文](https://arxiv.org/abs/2611.31036)

## 内容

arXiv:2611.31036v1 Announce Type: new
Abstract: A latent diffusion model's output has already passed through its autoencoder, so a second round trip changes it very little. This "d\'ej\`a vu" underlies reconstruction-based detectors of generated images; we analyse when it reveals a generated image and when it does not. Read by a frozen vision foundation model without training, the trace is strongest in intermediate layers, and, unlike pixel-level reconstruction error, it treats blur as a sign of a real image. It belongs to the generator's exact decoder: on Synthbuster, the exact decoders of Stable Diffusion 1.3, 1.4, 2 and XL are the strongest of eight autoencoders and catch 94-100% of their generators' images at a 5% false-alarm rate (SDXL's version identified post hoc), while near-identical versions catch 7-42%. A detector trained only on real photographs and their autoencoder copies matches one trained on 162k generated images on GenImage (+2.3 points, 95% CI [0.9, 3.7]) and complements it in fusion, but one resize with JPEG re-save, or a mild blur, costs it 19-27 points. Two lessons concern benchmarks. The in-the-wild benchmark Chameleon can be solved from image width alone. And on Synthbuster, how the real photographs are matched to the generated images' size decides whether our detector leads or trails (+4.4 or -9.7 points): the matching protocol alone can reverse a detector comparison. Code and per-image scores: https://github.com/iamsaugatpandey/deja-vae
