---
title: "AlphaAnything: Extending Pretrained RGB Generators to RGBA"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32413"
tags: ["AlphaAnything", "RGBA生成", "LoRA"]
---

# AlphaAnything: Extending Pretrained RGB Generators to RGBA

AlphaAnything在原潜空间为预训练RGB生成器插入LoRA与alpha分支，实现免重构预训练的RGBA生成。

[阅读原文](https://arxiv.org/abs/2610.32413)

## 内容

arXiv:2610.32413v1 Announce Type: new
Abstract: Existing RGBA generation methods commonly learn a transparency-specific representation through reconstruction, introducing an additional training stage and potentially altering the RGB decoding function inherited from pretrained models. We present AlphaAnything, a lightweight framework that extends pretrained RGB generators to RGBA directly in their original latent space, without RGBA reconstruction pretraining. AlphaAnything inserts LoRA modules into the generative transformer and attaches an alpha branch to the frozen RGB VAE decoder. Unidirectional RGB-to-alpha feature sharing allows opacity supervision to shape the generative latent while guaranteeing that, for any fixed latent, RGB decoding remains identical to that of the pretrained decoder. We further introduce Endpoint-Aware Alpha Loss (EA Loss), which derives opacity supervision from the complementary foreground--background weights used in compositing. It supports exact opacity endpoints and continuous partial transparency while emphasizing localized alpha errors. Experiments on text-to-RGBA and image-to-RGBA tasks across multiple pretrained RGB backbones demonstrate competitive generation quality, and controlled ablations validate the shared-latent training design and EA Loss.
