---
title: "Vernier: Learning to Resolve Subkilometer Surface Weather from Observations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39922"
tags: ["Vernier", "天气降尺度", "集合预报"]
---

# Vernier: Learning to Resolve Subkilometer Surface Weather from Observations

提出Vernier将3公里HRRR预报降尺度到100米，仅用稀疏站点监督，在2026年未见站点上CRPS优于概率基线。

[阅读原文](https://arxiv.org/abs/2611.39922)

## 内容

arXiv:2611.39922v1 Announce Type: new
Abstract: Wildfire response, agriculture, and urban heat planning need surface weather forecasts at finer scales than operational models provide, yet at these scales observations exist only at sparse weather stations. We present Vernier, which bias-corrects and downscales 3 km HRRR forecasts of 2 m temperature, 2 m dew point and 10 m wind to a 100 m grid, supervised only by these stations. Vernier learns a residual correction to a physics-based prior that adjusts HRRR for local terrain. A multi-stream encoder combines the forecast, prior and terrain with Earth-observation embeddings, and a surface-anchored decoder adds fine-scale detail. After deterministic training, we finetune Vernier with latent noise and dropout to generate ensembles. At inference, Searchlight uses neighborhood attention to coordinate each member's stochastic variations beyond the training tile, producing seamless fields in one pass per member without retraining. At unseen stations in the held-out year 2026, Vernier's ensembles achieve lower continuous ranked probability score (CRPS) than all compared probabilistic baselines, and their members better reproduce observed differences between nearby stations. Unlike the compared 100 m ensemble baselines, whose members are noisy or speckled, Vernier's members stay coherent. Its ensemble mean reduces HRRR's mean absolute error (MAE) by 59% for wind speed, 26% for temperature and 38% for dew point. Coarsening Vernier's forecasts to the HRRR grid barely changes MAE at stations, but erases much of the wind and temperature structure that lets high-resolution downscaling recover observed local contrasts. Trained on all eligible historical stations, Vernier outperforms all compared operational models in wind-speed and temperature error (MAE and CRPS), while WeatherNext 3 retains a small advantage for dew point. Vernier improves on station-specific calibration in probabilistic forecasts.
