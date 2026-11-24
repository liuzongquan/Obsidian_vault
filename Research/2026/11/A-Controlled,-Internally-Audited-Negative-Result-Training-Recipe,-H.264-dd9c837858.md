---
title: "A Controlled, Internally Audited Negative Result: Training Recipe, H.264 Compression Levels and a Frequency-Stream Deepfake Detector"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.28685"
tags: ["CAFRL", "H.264压缩", "深伪检测"]
---

# A Controlled, Internally Audited Negative Result: Training Recipe, H.264 Compression Levels and a Frequency-Stream Deepfake Detector

通过内部审计的对照实验表明频率流组件在匹配训练配方后无可检测增益，强调使用真实压缩级别训练。

[阅读原文](https://arxiv.org/abs/2608.28685)

## 内容

arXiv:2608.28685v3 Announce Type: replace
Abstract: We test CAFRL, which adds block-DCT and FFT-phase streams with compression-conditioned band attention, and an adversarial compression-invariance loss, to an EfficientNet-B0 face backbone for deepfake detection. Decision rules were frozen before the comparisons they govern were run; controls were matched on data, augmentation and, after an internal audit, training recipe; contrasts are paired on test videos. (1) Configuration result (registered STOP-gate, one seed): CAFRL as specified scored 3.66 AUC points below a backbone-matched EfficientNet-B0 at CRF 40 -- as configured, not an architectural effect. (2) Recipe sensitivity: the control's recipe recovered 3.96 points for CAFRL's own components (post-audit pre-specified); of changes reverted singly (one seed, descriptive), only the backbone learning rate's interval excluded zero, which replicated on two further seeds (exploratory; a sensitivity, not a causal decomposition). (3) Neutral result: at that baseline-derived recipe, the frequency-stream variants, not separately tuned, showed no detectable difference at the resolution of this experiment from the spatial control, under the evaluated configurations (post-audit pre-specified); a standalone frequency head scored 85.27 points at CRF 40 (exploratory). (4) One-configuration neutral result: the adversarial loss, restored at one strength, made no detectable difference (registered; 0.87 points, Holm-adjusted p = 0.084). (5) Registered three-seed results: real H.264 outperforms JPEG at matched mean PSNR, by 7.48 points at CRF 40 (averaged over CRF-40 exposure), and CRF-40-level data added 1.88 points averaged over codec. These findings, and the advice to train on real compression levels, cover FaceForensics++-family, GAN-era, single-pass H.264 data; diffusion content, transcoding chains and unknown codecs are untested.
