---
title: "RouteDiff: Low-Dose CT Denoising via Fidelity-Refinement Routing and Hypergraph State Regulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18786"
tags: ["RouteDiff", "低剂量CT", "扩散模型"]
---

# RouteDiff: Low-Dose CT Denoising via Fidelity-Refinement Routing and Hypergraph State Regulation

提出状态感知双路径扩散框架，融合保真与细节路径并以超图状态调控，四个数据集上PSNR与SSIM最优。

[阅读原文](https://arxiv.org/abs/2611.18786)

## 内容

arXiv:2611.18786v1 Announce Type: cross
Abstract: Diffusion models have become a strong prior for low-dose computed tomography (LDCT) restoration. However, existing samplers apply one structure-detail trade-off to the whole image, set the restoration emphasis of each step by the timestep, and derive each next state recursively from the current one, carrying its errors forward. We propose RouteDiff, a state-aware dual-route diffusion framework that routes detail to where it can be trusted, regulates each reverse step by the state it has reached, and re-enters the trajectory from an anchored estimate. Fidelity-Refinement Routing (FRR) equips one shared U-Net with a conservative fidelity route and a detail-oriented refinement route, fuses them pixel-wise with a confidence map, and exposes their disagreement as route evidence. Hypergraph State Regulation (HSR) organizes the current features and this evidence into a state hypergraph, whose soft hyperedges group scattered regions in the same state. Its readout yields an ordered stage judgment that modulates the bottleneck, and its incidence guides feature interaction in the skip connections. Estimate-Anchored Re-entry (EAR) re-projects a route-aware anchor onto the trajectory at a fixed step and hands the new state back to HSR to be judged again. With the ten network evaluations of its baseline, RouteDiff achieves the best peak signal-to-noise ratio (PSNR) and structural similarity index (SSIM) on four datasets with inserted, real and simulated noise (40.95 dB and 95.13% on Mayo 2020; 45.18 dB and 97.23% on Mayo 2016). It also generalizes to unseen doses of real scans and yields the highest Dice (80.92%) in downstream segmentation.
