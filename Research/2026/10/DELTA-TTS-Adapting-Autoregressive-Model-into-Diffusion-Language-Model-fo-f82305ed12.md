---
title: "DELTA-TTS: Adapting Autoregressive Model into Diffusion Language Model for Text-to-Speech"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.04140"
tags: ["DELTA-TTS", "离散扩散", "语音合成"]
---

# DELTA-TTS: Adapting Autoregressive Model into Diffusion Language Model for Text-to-Speech

提出DELTA-TTS，用LoRA将自回归TTS转为离散扩散模型，Seed-TTS test-en上WER 1.75%，生成速度提升3.3倍。

[阅读原文](https://arxiv.org/abs/2607.04140)

## 内容

arXiv:2607.04140v3 Announce Type: replace-cross
Abstract: Autoregressive (AR) text-to-speech (TTS) models generate discrete speech tokens sequentially, which makes inference slow and can degrade robustness, since local errors propagate to later positions and can escalate into hallucination. This limitation stems from their left-to-right AR commitment: each token must be determined before future speech-token context is available. However, such ordering is not an inherent requirement for TTS, since the model receives the full input text before synthesis. In this paper, we introduce DELTA-TTS, a lightweight LoRA-based adaptation framework that converts a pretrained AR TTS model into a discrete diffusion language model (dLLM) for confidence-ordered speech-token decoding. To better capture the local structure of speech, DELTA-TTS incorporates a convolution module that injects local acoustic context, together with a 1/t-weighted training objective and a time-shifted inference schedule that together defer low-confidence positions to later steps. Trained on only 585 hours of LibriTTS, DELTA-TTS achieves a 1.75% WER on Seed-TTS test-en, outperforming its AR backbone while generating tokens 3.3 times faster. Further analysis shows that DELTA-TTS produces sharper text-speech alignment, increases overall decoding confidence, and mitigates the hallucinations observed in AR generation. Audio samples, inference code, and model weights are available at https://slpr-lab.github.io/DELTA-TTS.
