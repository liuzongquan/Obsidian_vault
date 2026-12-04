---
title: "Clay v1.5: An Open Sensor-Agnostic Earth Observation Foundation Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35966"
tags: ["Clay v1.5", "地球观测", "基础模型"]
---

# Clay v1.5: An Open Sensor-Agnostic Earth Observation Foundation Model

发布311M参数开源地球观测基础模型Clay v1.5技术报告，在43项基准上取得中位94%的相对成绩。

[阅读原文](https://arxiv.org/abs/2611.35966)

## 内容

arXiv:2611.35966v2 Announce Type: replace
Abstract: Earth observation imagery serves environmental, climate, and humanitarian work at global scale, but turning it into actionable insights often takes specialist pipelines and large amounts of compute. Foundation models aim to provide one reusable backbone generalizing across tasks. Clay v1.5 is an open (Apache-2.0), 311M-parameter ViT-L/8 masked autoencoder for Earth observation. It is conditioned on band wavelengths and ground sample distance (GSD), so one frozen checkpoint embeds optical and SAR band combinations across resolutions. It was pretrained on 72.1M 256x256 pixel chips from seven public collections (LINZ, NAIP, Sentinel-1/2, Landsat 8/9 L1 and L2, and MODIS). The Clay project released it in November 2024 without a technical report until this one. We document the released model and its two-stage training. We evaluate the model on 43 benchmarks (0.1-300 m GSD, 2-21 bands). We take classification and segmentation scores from an independent leaderboard and its harness, and run the tasks the leaderboard does not cover ourselves. General RGB backbones lead on RGB scenes. Multi-temporal Sentinel models lead on seasonal crop, land-cover, and tree-genus tasks, where Clay is weakest. Clay's median score on the leaderboard's 15 classification datasets is 98% of the best model, and its median over all 43 benchmarks is 94%. With a frozen linear probe, it leads two 0.1-1 m segmentation tasks; on one of them, models with multi-scale decoders score higher. We close with four lessons from two years of use, on decoders, readout and cross-sensor alignment, dimensionality reduction, and probe choice.
