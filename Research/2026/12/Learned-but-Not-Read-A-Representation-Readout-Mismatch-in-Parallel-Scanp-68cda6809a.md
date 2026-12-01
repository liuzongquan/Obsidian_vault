---
title: "Learned but Not Read: A Representation Readout Mismatch in Parallel Scanpath Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40100"
tags: ["注视路径预测", "读出校准", "ScanMatch"]
---

# Learned but Not Read: A Representation Readout Mismatch in Parallel Scanpath Prediction

发现并行注视路径模型表示与读出失配，校准推理读出使ScanMatch从0.364升至0.519。

[阅读原文](https://arxiv.org/abs/2611.40100)

## 内容

arXiv:2611.40100v1 Announce Type: new
Abstract: We identify a mismatch between representation and readout in parallel scanpath models that supervise per-fixation spatial distributions but output coordinates through a separate regression head. In a controlled model family, replacing the regression output with the spatial map expectation on the same checkpoint significantly improves all six metrics on COCO-Search18 target-present, and sharpened readout still helps when the regression head reads the full spatial map. Building on this finding, we propose calibrated inference readout. It combines temperature-sharpened spatial readout (SR) with development-set termination calibration (TC). For checkpoints with a supervised spatial head, it requires no retraining, introduces no new learnable parameters, and adds no extra forward passes. After locking the readout rule and calibrating termination on each development set, SR raises ScanMatch by 0.045 at fixed termination on target-absent and AiR-D, and SR + TC improves all six metrics over native predictions. In an exploratory target-present evaluation, ScanMatch rises from 0.364 to 0.519. SR alone also improves all six metrics on Gazeformer equipped with an auxiliary spatial head. Under matched readout and termination, paired comparisons detect no additional gain from end-to-end training through the spatial map. HAT-SF, our shared-feature adaptation of the autoregressive HAT, remains more accurate on several metrics. These findings suggest that spatial supervision should be evaluated together with the readout that translates the learned representation into fixations.
