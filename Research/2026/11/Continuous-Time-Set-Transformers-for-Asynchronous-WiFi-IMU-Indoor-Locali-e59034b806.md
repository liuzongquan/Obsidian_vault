---
title: "Continuous-Time Set-Transformers for Asynchronous WiFi-IMU Indoor Localization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13057"
tags: ["连续时间Transformer", "WiFi-IMU", "室内定位"]
---

# Continuous-Time Set-Transformers for Asynchronous WiFi-IMU Indoor Localization

用连续时间集合Transformer处理异步WiFi与IMU观测，免重采样统一融合，跨会话漂移下优于基线。

[阅读原文](https://arxiv.org/abs/2611.13057)

## 内容

arXiv:2611.13057v1 Announce Type: cross
Abstract: Indoor localization commonly combines WiFi received signal strength indicator (RSSI) fingerprints with inertial measurements. However, these sensor streams are sampled asynchronously at different rates; therefore, observations rarely align in time and may be missing or stale. Most existing methods resample the data onto a shared clock and process each modality using a separate branch. We instead present a continuous-time transformer that represents observations as an unordered set of timestamped tokens. Each token encodes its measurement, modality, and elapsed time since acquisition. A single attention block jointly fuses information across modalities and time, avoiding both resampling and modality-specific branches while remaining invariant to token order. During training, we randomly mask entire modalities and individual observations, enabling the model to operate under missing or outdated inputs. We validate the modality-specific encoders on their respective benchmarks and evaluate the fused model on both simulated and real datasets, including a crosssession dataset collected on unseen days. The proposed approach improves upon an open WiFi fingerprinting baseline under cross-session drift, remains competitive with learned fusion and dead-reckoning baselines, and degrades gracefully as observations become missing or stale. These results suggest that a single continuoustime transformer provides a practical framework for indoor localization from asynchronous sensors.
