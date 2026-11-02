---
title: "TADP: Dual-Branch Temporally Adaptive Differential Privacy for Expression-Aware Video Anonymization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41642"
tags: ["TADP", "差分隐私", "视频匿名化"]
---

# TADP: Dual-Branch Temporally Adaptive Differential Privacy for Expression-Aware Video Anonymization

提出TADP双分支时变差分隐私框架，在表情视频中降低身份泄漏并保持表情识别效用。

[阅读原文](https://arxiv.org/abs/2610.41642)

## 内容

arXiv:2610.41642v1 Announce Type: new
Abstract: We present TADP, a temporally adaptive differential privacy (DP) framework for inference-time privacy-preserving video generation under fixed-length clip-replacement adjacency. TADP uses a dual-branch design to extract identity and expression representations, clips and privatizes both branches with temporally adaptive Gaussian mechanisms whose noise scales depend only on preceding privatized releases within the same clip and are bounded below by history-uniform calibrated minima, and accounts for their joint release via adaptive R\'{e}nyi Differential Privacy (RDP) composition. The clip-level RDP guarantee is converted to $(\varepsilon,\delta)$-differential privacy, while soft quantization and subsequent temporal processing are applied only after privatization as DP post-processing. Experiments on facial expression datasets show reduced identity leakage under evaluated attacks, usable perceptual quality and temporal stability, and high facial expression recognition utility relative to the evaluated privacy-preserving baselines. TADP formally satisfies clip-level DP and empirically provides a favorable privacy--utility trade-off under the evaluated threat models and datasets.
