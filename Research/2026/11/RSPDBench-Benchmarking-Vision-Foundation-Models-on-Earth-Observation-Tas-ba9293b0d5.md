---
title: "RSPDBench: Benchmarking Vision Foundation Models on Earth Observation Tasks Under Physically Grounded Remote-Sensing Product Degradations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.23427"
tags: ["RSPDBench", "遥感退化", "基础模型"]
---

# RSPDBench: Benchmarking Vision Foundation Models on Earth Observation Tasks Under Physically Grounded Remote-Sensing Product Degradations

发布RSPDBench，按遥感产品物理退化评估视觉基础模型，揭示退化敏感性的结构化差异。

[阅读原文](https://arxiv.org/abs/2609.23427)

## 内容

arXiv:2609.23427v3 Announce Type: replace
Abstract: Vision foundation models for Earth observation (EO) are commonly evaluated on clean benchmarks, but operational EO products can already contain spatial, radiometric, alignment, noise, and harmonization defects before reaching the model. Generic image corruptions and broad domain shifts do not isolate these product-level failures. We introduce \textbf{RSPDBench}, a physically grounded \textbf{r}emote-\textbf{s}ensing-\textbf{p}roduct \textbf{d}egradation \textbf{b}enchmark that evaluates seven foundation-model entries and two supervised baselines on five EO datasets under primitive degradations and compound product chains. Its degradation parameters follow published Sentinel-2 and Landsat~8 specifications and are checked against Sentinel-2's paired $10\,\mathrm{m}$ and $20\,\mathrm{m}$ near-infrared bands. We evaluate each model under its own native protocol and measure robustness as the drop from its own clean baseline. Our analysis reveals that degradation sensitivity is strongly structured: (i) the resolution-conditioned encoder is the most robust to resolution loss yet the most sensitive to radiometric gain on satellite products, (ii) the same physical defect can hurt one model while helping another, and (iii) model rankings under resolution loss and radiometric gain are largely reversed. Compound chains add up to $38$ percentage points of drop beyond their strongest component. On m-BigEarthNet, retraining the probe on degraded views removes about 75\% of the noise and harmonization losses, but resolution loss still costs about 20\% of the clean score. EO robustness must therefore be measured against the structured defects of remote-sensing products, not by clean accuracy or generic perturbations alone. Code: https://github.com/Tanjim131/RSPDBench
