---
title: "KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40827"
tags: ["KLI-Quant", "W4A4量化", "扩散模型"]
---

# KLI-Quant: Task-Sensitive W4A4 Quantization for Diffusion Models via Decoupled Activation and Weight Error Control

提出KLI-Quant W4A4扩散模型后训练量化，解耦激活与权重误差，视频生成质量领先并提速。

[阅读原文](https://arxiv.org/abs/2611.40827)

## 内容

arXiv:2611.40827v1 Announce Type: new
Abstract: Diffusion models have become the leading approach to high-fidelity image and video generation, but their large memory footprint and long sampling latency make deployment costly. Quantizing both weights and activations to 4 bits (W4A4) substantially reduces both, but makes generation quality hard to preserve. At this aggressive precision, keeping a small high-precision low-rank branch to absorb outliers, as in SVDQ, has proven effective. Such methods, however, still fall short for two reasons: their calibration objective, the layer output error, fails to reflect the error in the network output of the denoising step (the step output error), and their bypass allocation primarily targets weight reconstruction rather than transmitted activation error. We propose KLI-Quant, a W4A4 post-training quantization framework for diffusion models that addresses both limitations. First, KLI-Quant weights the calibration objective by downstream sensitivity, estimated from a frozen full-precision model, so that the objective tracks the step output error rather than the layer output error. Second, it retains this low-rank bypass but regroups the deployed layer error into an activation term that depends on the bypass but not on residual quantization codes, and a weight term measured under quantized inputs. This grouping defines complementary targets for two-stage calibration, first allocating the bypass against activation error and then calibrating the residual weights under quantized inputs. We further provide efficient W4A4 kernels for the resulting two-branch layer. On MiniMax-H3, KLI-Quant achieves state-of-the-art video generation quality among the evaluated W4A4 methods, while achieving a $3.12\times$ average GEMM speedup and a $1.93\times$ end-to-end speedup over BF16.
