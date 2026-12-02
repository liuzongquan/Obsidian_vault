---
title: "Tone transfer, not bit depth, governs the lesion-detectability cost of presentation processing in simulated for-processing mammograms: bit depth is free, the tone curve is not"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01857"
tags: ["乳腺摄影", "色调曲线", "AUC"]
---

# Tone transfer, not bit depth, governs the lesion-detectability cost of presentation processing in simulated for-processing mammograms: bit depth is free, the tone curve is not

在模拟乳腺摄影数据上验证位深几乎无成本，对数色调转换使AUC从0.755降至0.548，反向恢复后可完全复原。

[阅读原文](https://arxiv.org/abs/2612.01857)

## 内容

arXiv:2612.01857v1 Announce Type: cross
Abstract: Mammography artificial intelligence is almost always trained on FOR PRESENTATION images, because FOR PROCESSING images are rarely retained, and the resulting loss is commonly attributed to reduced dynamic range. We tested that attribution on a 1,200-case simulated for-processing cohort (M-SYNTH) with a frozen 352-case test split, presenting identical exposures to a fixed feature bank with a gradient-boosted classifier as 16-bit detector-linear counts and as a presentation chain (logarithmic attenuation, percentile windowing, 8-bit requantisation). The area under the curve (AUC) was 0.7551 raw against 0.5476 processed, a paired difference of +0.2075 (95% CI +0.1334 to +0.2815; DeLong p = 4.0e-08), about twice the minimum detectable effect at the realised split. In an exploratory decomposition, bit depth had no detectable cost (8-bit linear 0.7739), while the logarithmic transfer alone cost 0.1777; inverting it restored 0.7551 exactly, and inverting from an 8-bit logarithm returned 0.7573. The logarithmic transfer removes no information this reader uses, only its readability, and recovery requires knowledge of the transfer function; the windowing step was not inverted. Simulated quantum-kernel arms showed no advantage. The penalty is measured for a fixed feature-bank reader; a learned-reader comparison was not interpretable. The cohort is simulated; clinical replication is the next step.
