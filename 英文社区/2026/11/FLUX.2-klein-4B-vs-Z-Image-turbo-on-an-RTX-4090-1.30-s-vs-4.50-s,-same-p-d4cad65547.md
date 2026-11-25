---
title: "FLUX.2 [klein] 4B vs Z-Image turbo on an RTX 4090: 1.30 s vs 4.50 s, same prompts"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-25T12:01:15+08:00"
link: "https://discuss.huggingface.co/t/flux-2-klein-4b-vs-z-image-turbo-on-an-rtx-4090-1-30-s-vs-4-50-s-same-prompts/192513"
tags: ["FLUX.2 klein", "Z-Image turbo", "RTX 4090实测"]
---

# FLUX.2 [klein] 4B vs Z-Image turbo on an RTX 4090: 1.30 s vs 4.50 s, same prompts

开发者实测 FLUX.2 klein 4B 与 Z-Image turbo 在 RTX 4090 上同 prompt 的耗时与文字渲染差异。

[阅读原文](https://discuss.huggingface.co/t/flux-2-klein-4b-vs-z-image-turbo-on-an-rtx-4090-1-30-s-vs-4-50-s-same-prompts/192513)

## 内容

Hi everyone. I added a compare page to ModelsThatRun, a free solo side project with no ads and no sign-up. You can put two text-to-image models side by side on the same prompts.

I measured FLUX.2 [klein] 4B and Z-Image turbo on my RTX 4090, each at its official settings. Both were 1024×1024, bf16, batch 1. klein 4B was 1.30 s per image at 4 steps, guidance 1, with a 20.0 GiB VRAM peak. Z-Image turbo was 4.50 s per image at 9 steps, guidance 0, with a 22.7 GiB VRAM peak. The step counts are different, so the times are not a like-for-like comparison. Both look OK for commercial use (code and weights Apache-2.0, checked 10 Nov 2026). Turbo only just fits in 24 GB, so it is tight if anything else is using the card.

Timing was 2 warm-up images, then 10 timed images, median of 3 runs. The timer covers text encoding, every denoising step, and the VAE decode. Environment: driver 580.173.02, CUDA 13.0, torch 2.14.1+cu130, diffusers 0.42.1, seed 0.

I used the same 14 prompts and the same seed for both. On the bakery sign that should read “FRESH BREAD DAILY”, klein 4B wrote “FRESH BREADD AILLY” and Z-Image turbo got it right.

Compare page: [Compare models | ModelsThatRun](https://modelsthatrun.dev/compare/?m=flux-2-klein:4b,z-image:turbo)

Limits: one 4090, one seed, 14 prompts. I marked the failures by eye.

If there are models you’d want added next, let me know.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/flux-2-klein-4b-vs-z-image-turbo-on-an-rtx-4090-1-30-s-vs-4-50-s-same-prompts/192513)
