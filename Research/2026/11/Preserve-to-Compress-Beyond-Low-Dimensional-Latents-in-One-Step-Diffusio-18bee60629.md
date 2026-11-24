---
title: "Preserve to Compress: Beyond Low-Dimensional Latents in One-Step Diffusion Codec"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30154"
tags: ["PICS", "扩散编解码", "图像压缩"]
---

# Preserve to Compress: Beyond Low-Dimensional Latents in One-Step Diffusion Codec

PICS用信息保持适配器改进一步扩散编解码，在Kodak等上较StableCodec BD-rate省52.64%。

[阅读原文](https://arxiv.org/abs/2611.30154)

## 内容

arXiv:2611.30154v1 Announce Type: new
Abstract: Pretrained latent diffusion models bring powerful generative priors to ultra-low-bitrate image compression, but their latent spaces reflect a reconstruction--generation tradeoff. Low-dimensional latents reduce modeling cost but can discard image details, while higher-dimensional latents improve reconstruction yet make diffusion optimization harder under a fixed computational budget. Generative codecs that adopt these pretrained spaces also inherit this compromise, even though compression requires fidelity to a specific source image. In particular, low-dimensional latent interfaces can discard source details before coding and restrict how much decoded information reaches the image decoder. We propose Preserving Information for Compression and Synthesis (PICS), a one-step generative image compression framework that adapts these interfaces to preserve source information. Our Information-Preserving Adaptors (IPAs) expose richer features for coding and retain decoded information throughout reconstruction, while deferred decoder adaptation stabilizes training and helps the image decoder exploit the expanded representations. Experiments on Kodak, DIV2K, and CLIC 2020 show average BD-rate savings of 52.64% and 39.61% over StableCodec at matched LPIPS and DISTS, respectively.
