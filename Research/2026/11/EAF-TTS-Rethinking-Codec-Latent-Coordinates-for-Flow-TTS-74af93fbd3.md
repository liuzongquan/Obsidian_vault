---
title: "EAF-TTS: Rethinking Codec-Latent Coordinates for Flow TTS"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27214"
tags: ["EAF-TTS", "ZCA坐标", "流式TTS"]
---

# EAF-TTS: Rethinking Codec-Latent Coordinates for Flow TTS

提出codec潜空间ZCA坐标协议，不改结构即提升自然度代理指标0.405，ZCA-5在保持增益下RTF降低3.34倍。

[阅读原文](https://arxiv.org/abs/2611.27214)

## 内容

arXiv:2611.27214v1 Announce Type: cross
Abstract: Latent text-to-speech (TTS) systems generate codec latents decoded by a frozen decoder, but good reconstruction does not ensure geometry suitable for Flow generation from isotropic Gaussian noise. We present Embedded Acoustic Flow TTS (EAF-TTS), an acoustic-latent adaptation of ELF with phone- and duration-conditioned generation, shared-network terminal correction, and frozen WaveVAE decoding. EAF-TTS supports a fixed ZCA interface estimated from training data and adding no learned parameters. The codec, conditioning modules, Flow backbone, and 20-call inference are shared. The intervention is the full ZCA coordinate protocol---training and sampling coordinates, induced loss metric, and terminal perturbation---not an inference-only transform. In single-speaker LJSpeech, the 64-D training-latent covariance has condition number 1355.44. On text-disjoint Val399 strict-GT with fixed E100 raw checkpoints across three matched seeds, ZCA improves UTMOS22 Strong---an automatic naturalness proxy, not human MOS---by $+0.405\pm0.027$ over Scalar normalization (mean $\pm$ seed SD of per-seed paired differences). Absolute scores remain below codec-reference levels. Without retraining, ZCA-5 retains $+0.375\pm0.027$ UTMOS over Scalar-20 while reducing generation-path RTF by $3.34\times$. This three-seed analysis shows no statistically detectable WER or exact-match degradation, but does not establish equivalence. ZCA-3 gives $5.03\times$ with a $+0.165$ UTMOS advantage. At matched reduced call counts, ZCA's advantage shrinks, indicating full-step headroom rather than better low-step integration. A secondary text-only selected-checkpoint result is directionally consistent but confounded by checkpoint type. We claim only proxy-naturalness and measured quality--latency effects within this protocol; human listening, blind text, and broader validation remain necessary.
