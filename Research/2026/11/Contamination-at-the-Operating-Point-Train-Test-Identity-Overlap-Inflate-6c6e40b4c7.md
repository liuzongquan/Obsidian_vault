---
title: "Contamination at the Operating Point: Train-Test Identity Overlap Inflates Low-FMR Face Recognition Accuracy by an Order of Magnitude"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29629"
tags: ["人脸识别", "训练测试重叠", "FMR"]
---

# Contamination at the Operating Point: Train-Test Identity Overlap Inflates Low-FMR Face Recognition Accuracy by an Order of Magnitude

审计发现训练集与测试集身份重叠会随FMR降低放大误差，去除污染身份后FNMR最高升13.9倍。

[阅读原文](https://arxiv.org/abs/2611.29629)

## 内容

arXiv:2611.29629v1 Announce Type: new
Abstract: Face verification systems are deployed by selecting a decision threshold that achieves a target false match rate (FMR); performance is then reported as the corresponding false non-match rate (FNMR). In practice, deployed systems operate at FMR $\le 10^{-6}$, but widely used benchmarks can share identities with the models' training corpora. Prior work (Wu et al., 2024) measures the resulting optimistic bias as a small additive change in 10-fold accuracy (up to 1.01 percentage points). We show that the bias is neither small nor constant: it is a multiplicative error that grows as FMR falls. First, we audit train-test overlap with a detector calibrated against a null distribution (rather than a hand-tuned threshold). Relative to WebFace42M, we flag 88.6% of MS1MV3 identities and 14.3% of IJB-C subjects as present, despite WebFace260M's published de-overlap explicitly naming IJB-C. Manual review of 100 flagged IJB-C subjects confirms 69.2%, implying a residual overlap of roughly 9.9%. Second, holding the model fixed, removing only the contaminated identities from the test set increases FNMR by 3.6$\times$ at FMR=$10^{-4}$, 6.3$\times$ at FMR=$10^{-5}$, and 13.9$\times$ at FMR=$10^{-6}$, while a same-size random removal does not. The effect is traced to a shorter impostor tail that lowers the threshold. The magnitude of the shift depends on the training corpus and does not cancel betweent margin between our model and a publicbaseline by half. Third, we give the first direct measurement of the effective number of independent impostor comparisons in IJB-C: only 2.7 million effectively independent comparisons at FMR=$10^{-6}$, which is below all commonly accepted reporting rules. Finallyth a known training corpus, we build areal-face protocol with audited zero overlap that resolves FMR=$10^{-8}$.
