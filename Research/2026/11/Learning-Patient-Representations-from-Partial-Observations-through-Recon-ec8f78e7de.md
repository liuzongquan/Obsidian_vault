---
title: "Learning Patient Representations from Partial Observations through Reconstruction and Latent Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37749"
tags: ["GLIMPSE", "EHR", "自监督预训练"]
---

# Learning Patient Representations from Partial Observations through Reconstruction and Latent Prediction

GLIMPSE仅编码观测值并加入整体住院表征预测目标，在成人与儿童队列上优于现有自监督编码器。

[阅读原文](https://arxiv.org/abs/2611.37749)

## 内容

arXiv:2611.37749v1 Announce Type: cross
Abstract: Intensive-care records only provide partial observations of a patient: measurements are sparse, irregular and noisy, and their choice and timing follow clinical practices that vary across clinicians and hospitals. Moreover, clinical risk and diagnosis predictions are most useful early on in a stay, and labels for these tasks are scarce and costly to acquire, as many require expert review. Self-supervised pretraining can learn the structure of large unlabelled cohorts and yield reusable representations, but its dominant objectives, masked reconstruction and forecasting, operate in input space: they supervise the representation only through errors on individual measured values, which incentivizes retaining low-level detail instead of semantics. We introduce GLIMPSE (Global Latent Inference and Masked Prediction for Sparse EHR), a sparse masked autoencoder that encodes only observed measurements and adds a latent prediction objective whose target lies largely outside its context: it predicts the representation of a whole stay from a glimpse of it. On two adult and one paediatric cohort, GLIMPSE learns better representations than state-of-the-art self-supervised encoders for mortality, length-of-stay and diagnosis prediction, and its advantage over these encoders grows when labels are scarce and holds when observations are limited.
