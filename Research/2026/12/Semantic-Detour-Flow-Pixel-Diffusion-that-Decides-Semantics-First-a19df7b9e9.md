---
title: "Semantic Detour Flow: Pixel Diffusion that Decides Semantics First"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38522"
tags: ["Detour", "像素扩散", "DINOv2"]
---

# Semantic Detour Flow: Pixel Diffusion that Decides Semantics First

提出高噪期跟随DINOv2语义特征、低噪期转回像素的扩散路径，20轮训练即把FID-10k从92.8降至38.8。

[阅读原文](https://arxiv.org/abs/2611.38522)

## 内容

arXiv:2611.38522v1 Announce Type: new
Abstract: Diffusion models trained in semantic latent spaces converge much faster than pixel-space models, but rely on decoders that limit fine details. We attribute this gap to the denoising target at high noise: the posterior mean of pixels is blurry, whereas that of self-supervised features forms a semantic prototype that preserves content. Motivated by this observation, we propose Detour, a pixel-space flow that follows frozen DINOv2 features at high noise before transitioning to pixels at low noise. A single network trained with a unified velocity loss learns semantics near noise and fine details near data, while sampling follows a pixel-space ODE without an encoder or decoder. On ImageNet, with the same network and 20 training epochs, Detour reduces FID-10k from 92.8 to 38.8 compared to standard pixel flow, achieving FID-50k scores of 1.43 at 256x256 and 1.59 at 512x512 with longer training. The path requires no class labels and extends naturally to text-to-image generation: with matched networks, Detour achieves comparable text alignment with 1.5x fewer training iterations. A 3.3B model achieves GenEval / DPG-Bench scores of 0.88 / 87.4 at 1024x1024 and 0.90 / 87.8 at 512x512, outperforming the compared pixel-space models at both resolutions while preserving fine textures and rendered text that semantic latent decoders may lose. Code are available at https://github.com/quandao10/detour-flow.
