---
title: "SWADDL: Sampling global ocean wave state from wind history with a diffusion model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.26389"
tags: ["SWADDL", "海浪状态", "扩散模型"]
---

# SWADDL: Sampling global ocean wave state from wind history with a diffusion model

提出扩散生成模型SWADDL，由10天风场直接采样全球海况，比谱波浪模型快约20倍并给出校准集合离散度。

[阅读原文](https://arxiv.org/abs/2606.26389)

## 内容

arXiv:2606.26389v2 Announce Type: replace-cross
Abstract: Predicting ocean wave state (sea state) is essential for maritime operations and coupled Earth system modeling, yet spectral wave models remain too computationally expensive for many applications, including online coupling to climate models and ensemble-based probabilistic prediction. Existing AI-based wave models are largely deterministic and limited to bulk wave state variables such as significant wave height. Here we present SWADDL (Sampling WAve state Distribution using Diffusion modeL), a generative model that samples global sea state conditioned on 10 days of global wind forcing, without autoregressive time-stepping. Beyond bulk variables, SWADDL estimates wave-partition variables and derived quantities such as Stokes drift and mean square slope. Trained on a 30-year global WAVEWATCH-III hindcast, SWADDL runs roughly 20 times faster than the spectral model while delivering skillful predictions and calibrated ensemble spread for bulk variables. Over six test years, SWADDL reproduces the large-scale patterns and seasonal cycle of the wave climate, and a residual variant that samples departures from a deterministic prediction further reduces regional climatological biases and achieves the lowest probabilistic error. Our results suggest that diffusion-based sea state sampling offers a promising path toward probabilistic wave forecasting and efficient coupling of sea state information into Earth system models.
