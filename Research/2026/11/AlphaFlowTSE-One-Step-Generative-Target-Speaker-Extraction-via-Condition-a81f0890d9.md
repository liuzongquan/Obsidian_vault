---
title: "AlphaFlowTSE: One-Step Generative Target Speaker Extraction via Conditional AlphaFlow"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.10701"
tags: ["AlphaFlowTSE", "目标说话人提取", "单步生成"]
---

# AlphaFlowTSE: One-Step Generative Target Speaker Extraction via Conditional AlphaFlow

提出AlphaFlowTSE，将目标说话人提取表述为混合到目标的有限区间传输，实现单步生成。

[阅读原文](https://arxiv.org/abs/2603.10701)

## 内容

arXiv:2603.10701v2 Announce Type: replace-cross
Abstract: Target speaker extraction (TSE) aims to recover the speech of a specified speaker from a multi-talker mixture using a short enrollment utterance from that speaker. Real conversational applications require both high extraction quality and low-latency inference across complex mixture conditions. Existing generative TSE approaches improve speech fidelity, but diffusion and flow-based models usually rely on multi-step sampling. One-step variants reduce iterative inference cost, yet often require estimating a trajectory coordinate related to the mixing ratio, introducing an additional dependency. We propose AlphaFlowTSE, which formulates TSE as finite-interval transport from the observed mixture to clean target speech. AlphaFlowTSE learns a conditional mean velocity along a mixture-to-target trajectory and uses a JVP-free AlphaFlow objective that combines local trajectory matching with interval-consistent teacher--student supervision. This parameterization supports predictor-free inference while remaining compatible with an optional MR-enabled configuration. At separator NFE$=1$, the MR-enabled configuration attains the highest PESQ, ESTOI, and SI-SDR among the compared one-step systems on Libri2Mix; under predictor-free inference on REAL-T PRIMARY, AlphaFlowTSE yields lower downstream ASR error rates and higher target-speaker similarity.
