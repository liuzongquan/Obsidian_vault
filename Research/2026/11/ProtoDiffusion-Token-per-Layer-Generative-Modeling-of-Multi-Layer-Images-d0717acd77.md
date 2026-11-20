---
title: "ProtoDiffusion: Token-per-Layer Generative Modeling of Multi-Layer Images"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26586"
tags: ["ProtoDiffusion", "多层图像", "扩散模型"]
---

# ProtoDiffusion: Token-per-Layer Generative Modeling of Multi-Layer Images

提出ProtoDiffusion，用共享空间原型和每层候选向量表示多层图像，文本到设计达66.41 FID并快19.1倍。

[阅读原文](https://arxiv.org/abs/2611.26586)

## 内容

arXiv:2611.26586v1 Announce Type: new
Abstract: Graphic designs are ordered compositions of RGBA layers whose separation enables selection, movement, and reuse. Existing layered models represent each layer with a full-canvas or region-sized spatial latent grid, so representation size grows with the cumulative spatial extent of the layers. We present ProtoDiffusion, a latent-diffusion framework built on ProtoVAE, a multi-layer variational autoencoder that encodes a design into one shared spatial prototype and one candidate vector per layer. Each candidate conditions a shared decoder to reconstruct its corresponding RGBA layer. For $N$ layers, the representation contains $HW+N$ tokens before backbone-specific packing, compared with $NHW$ for full-grid-per-layer representations. ProtoDiffusion jointly denoises the prototype and a fixed set of candidate slots, conditioned on an image or text, with bounding boxes as optional layout guidance. The model leaves unneeded slots empty and determines the number of layers and, in absence of boxes, their layout, requiring neither as input. The same architecture supports both image-to-design and text-to-design. ProtoVAE achieves high-fidelity reconstruction from its compact shared latent representation, reaching 40.43 dB PSNR on layer crops. On the LayerD evaluation split, image-to-design achieves RGB L1 scores of 0.040 with bounding boxes and 0.057 without, with box-guided alpha soft IoU (0.850) comparable to the strongest fine-tuned baseline (0.871). On merged images, text-to-design reaches 66.41 FID versus 86.84 for FLUX.2 [klein], achieves a 0.860 text-accuracy score, and runs $19.1\times$ faster than the same-backbone generation-then-decomposition cascade.
