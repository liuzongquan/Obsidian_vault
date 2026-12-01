---
title: "Persistence Floors: What Copying the Last Frame Already Scores in World-Model Evaluation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39709"
tags: ["持久性基线", "世界模型评测", "DINO-WM"]
---

# Persistence Floors: What Copying the Last Frame Already Scores in World-Model Evaluation

指出世界模型评测中复制上一帧的持久性基线已很高，提出对归一化不变的lift指标。

[阅读原文](https://arxiv.org/abs/2611.39709)

## 内容

arXiv:2611.39709v1 Announce Type: cross
Abstract: World models are routinely evaluated by how closely their predictions match the future: latent error, variance explained, LPIPS and SSIM of decoded frames. Every such number has a trivial reference that is rarely reported, which is the score obtained by copying the most recent observation forward. We measure this persistence floor on four released world models: DINO-WM, an independent retrain of it, JEPA-WM and LeWM. Each is scored with its own code, on its own validation split, with prediction and floor computed in one pass. The floor is high, and copying alone clears an absolute 0.5 threshold in 28 of 38 (model, environment, read-out) cells. Within a single checkpoint, the choice among three read-outs of the same visual latent moves the floor by 0.55 to 1.37, depending on model and environment. Across three independently trained models on one encoder family, the floors agree to within 0.005 when read per dimension and 0.03 when read per patch, so the floor is fixed by the encoder, the data and the read-out before any predictor is trained. We report lift = (v - floor)/(ceiling - floor), which for variance explained is the mean-square-error skill score against persistence. We prove that lift is invariant to the read-out's normalization and confirm it on public checkpoints: between two read-outs the raw score of an untrained predictor moves by up to 1.86, while its lift moves by less than 2x10^-4. We also place the floor beside published tables. DINO-WM's own LPIPS and SSIM beat copying by a wide margin, while all four PushT LPIPS baselines in the same table score worse than copying the previous frame.
