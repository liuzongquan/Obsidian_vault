---
title: "ProxySearch: Decoupled Inference-Time Scaling for Diffusion Models via Asymmetric Noise-Rank Transfer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23929"
tags: ["ProxySearch", "扩散模型", "推理时搜索"]
---

# ProxySearch: Decoupled Inference-Time Scaling for Diffusion Models via Asymmetric Noise-Rank Transfer

提出解耦推理时搜索ProxySearch，利用少步代理模型过滤噪声候选以收紧统计目标。

[阅读原文](https://arxiv.org/abs/2611.23929)

## 内容

arXiv:2611.23929v1 Announce Type: new
Abstract: Noise search at inference time improves text-to-image diffusion but requires many multi-step teacher rollouts per query. Distilled few-step models are now routinely released, yet their potential as proxies inside noise search is uncharacterized. We measure proxy-teacher rank agreement across three distillation regimes and three backbones (DiT, MMDiT, UNet) and find a sharp asymmetry. On our main pool, closed-form image statistics transfer from the proxy to the teacher (Spearman $\rho$ up to 0.80), while learned semantic scorers do not ($\rho \le$ 0.12). Paired null controls trace this rank to the first denoising step for coarse statistics and to distillation for finer ones. We use the asymmetry for noise search under a joint constraint: a semantic reward specifies content, and a numeric target specifies image statistics. In PROXYSEARCH, the proxy filters candidates by statistical match in 1 step, and the teacher returns the survivor with the highest semantic reward. No weight trades one objective against the other. On FLUX-1024, PROXYSEARCH tightens the statistical target by 21-23% at the same number of teacher trajectories, with no detected loss on the optimized reward.
