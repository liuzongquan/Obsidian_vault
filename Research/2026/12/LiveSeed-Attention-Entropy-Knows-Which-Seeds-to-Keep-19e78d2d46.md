---
title: "LiveSeed: Attention Entropy Knows Which Seeds to Keep"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00114"
tags: ["LiveSeed", "注意力熵", "扩散选种"]
---

# LiveSeed: Attention Entropy Knows Which Seeds to Keep

发现扩散模型早期自注意力熵可预测图像质量（Spearman 0.40），据此只完成高分种子，成本约为全量打分的十分之一。

[阅读原文](https://arxiv.org/abs/2612.00114)

## 内容

arXiv:2612.00114v1 Announce Type: new
Abstract: Picking the best of several seeds is the simplest way to spend more compute on a text-to-image diffusion model, but also wasteful: every candidate is completed, then judged by an evaluator. Early-pruning methods still need a judge: a reward model on decoded previews, a trained probe, or subject tokens extracted by a language model. We show that the generator already carries its own quality signal. The entropy of its self-attention (U-Nets, Hunyuan-DiT) or joint attention (MMDiTs), read during the first denoising steps, predicts how people will rate the finished image. On 800 expert-rated images, it correlates with image quality at Spearman 0.40 and 0.38 (SDXL, SD3.5-Medium), above seven tested post-hoc evaluators (<= 0.23), without decoding, auxiliary networks, or prompt annotation. LiveSeed turns this reading into a live selector: the N seeds of a prompt run as one batch, are scored at one or two early exits, and only the survivors are completed. Two findings shape the design: seed ranking requires within-prompt calibration rather than cross-prompt rating prediction, and the signal reflects emerging layout coherence rather than object presence. Under ABSS's protocol, with competing methods rerun on identical seeds across six backbones, LiveSeed-Max outperforms ABSS in 42 of 54 held-out comparisons and is never significantly worse. Selecting one of ten seeds costs 1.4-2.2x the time of one image, versus 10-14x for completing and scoring all ten. A crowd study of 28,800 ratings and 3,003 expert-ranked prompts further supports improved human preference.
