---
title: "Pop Goes the Verifier: Phoneme-Targeted Data Poisoning of Voice Liveness Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01095"
tags: ["语音活体检测", "数据投毒", "爆破音注入"]
---

# Pop Goes the Verifier: Phoneme-Targeted Data Poisoning of Voice Liveness Detection

提出在爆破音位置注入pop并叠加噪声的投毒攻击，较SyntheticPop更隐蔽但攻击强度中等。

[阅读原文](https://arxiv.org/abs/2611.01095)

## 内容

arXiv:2611.01095v1 Announce Type: cross
Abstract: Many Automated Speaker Verification Systems (ASVs) commonly employ liveliness detection techniques, such as VoicePop, which identify genuine speech by analyzing low- frequency pop bursts from plosive phonemes using Gammatone Frequency Cepstral Coefficients (GFCC) and an SVM classifier. While effective against traditional replay attacks, such systems are vulnerable to data poisoning techniques. Prior work shows that broadly applied SyntheticPop attacks can collapse model to accuracy to as low as 14.01% using only 20% poisoned samples, but the resulting artifacts are easily detectable when visualizing the waveform energies. This paper introduces Pop Goes the Verifier, a stealthier phoneme injection poisoning attack. By leveraging FastSpeech 2 (FS2) with a modified HiFi-GAN vocoder, we inject localized pop bursts at plosive phoneme locations and overlay subtle Gaussian noise to reduce the visibility of injected artifacts in waveform and spectrogram analysis. Using the ASVSpoof 2019 as the dataset, we observe that the approach achieves a moderate poisoning attack while providing greater resistance to signal-level inspection than the original SyntheticPop attack.
