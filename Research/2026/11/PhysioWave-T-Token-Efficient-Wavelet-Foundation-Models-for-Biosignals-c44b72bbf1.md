---
title: "PhysioWave-T: Token-Efficient Wavelet Foundation Models for Biosignals"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08969"
tags: ["PhysioWave-T", "小波基础模型", "生理信号"]
---

# PhysioWave-T: Token-Efficient Wavelet Foundation Models for Biosignals

提出面向EEG/ECG/sEMG的令牌高效小波基础模型，动态尺度折叠降低Transformer时延4.0-7.2倍，并在多项指标领先。

[阅读原文](https://arxiv.org/abs/2611.08969)

## 内容

arXiv:2611.08969v2 Announce Type: replace
Abstract: We present PhysioWave-T, a token-efficient wavelet foundation model family for EEG, ECG, and sEMG. Dynamic scale folding recombines $J+1$ wavelet subbands before tokenization, reducing the sequence from $(J+1)CS$ to $CS$ tokens for $J$ decomposition levels, $C$ channels, and $S$ temporal patches. Route-specific front ends and learned channel-name embeddings allow one Transformer per modality to handle diverse montages and sampling rates. Unseen configurations reuse the pre-trained backbone through a lightweight front end. We pre-train a 30M-parameter EEG model on over 15M windows spanning 19 to 128 channels, alongside ECG (30M) and sEMG (12M) encoders. Across four EEG routes, scale folding cuts Transformer latency by 4.0--7.2x and peak memory by 6.8--12.7x relative to scale expansion without accuracy loss. Our EEG encoder leads on eight of nine metrics against BENDR, BIOT, LaBraM, and EEGPT and surpasses LUNA-L on wearable seizure detection with fewer parameters. Reliability-aware latent fusion (RALF) combines summary tokens from the independently pre-trained encoders using per-sample reliability weights. On SeizeIT2, event sensitivity at 11 false alarms/h is 61.4% for EEG alone, 74.4% for RALF, and 78.9% for weighted-logit fusion. RALF raises window-level AUPRC from 0.321 (EEG alone) to 0.399. All six RALF training variants outperform weighted-logit and concatenation fusion on this metric. PhysioWave-T also achieves state-of-the-art sEMG accuracies and the highest macro-F1 on PTB-XL Super and Chapman-Shaoxing. Code and models are available at https://github.com/ForeverBlue816/PhysioWave.
