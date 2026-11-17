---
title: "FastGRN: Few-Step Generative Refinement Networks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20021"
tags: ["FastGRN", "少步生成", "离散Token"]
---

# FastGRN: Few-Step Generative Refinement Networks

FastGRN通过分布匹配与非均匀采样训练少步生成细化网络，3步在ImageNet 256上FID优于GRN。

[阅读原文](https://arxiv.org/abs/2611.20021)

## 内容

arXiv:2611.20021v1 Announce Type: new
Abstract: Generative Refinement Networks (GRN) generate an image by repeatedly re-predicting and refining every token of a discrete latent. They reach high fidelity, but need dozens of Markov steps. We therefore train few-step GRNs on the distribution of their own samples. We use its own uniform-state corruption to perform distribution matching on discrete tokens, which lets a discrete generator learn by backpropagation, and we pair noise with samples in the manner of rectified flow. We find that the steps of a few-step GRN do not carry the same amount of information or the same repair load. We therefore exploit its discrete refinement during training and build few-step GRNs in three parts. Oversampling samples the student with more steps than it was trained for and refines its judge on these samples. Non-uniform sampling trains only the last step and hands it most of the information at sampling time. Refinement confidence keeping holds on to the tokens the student is already sure of. We train a fast class-conditional generator on ImageNet 256 and, with the same method, a 2B text-to-image model. On ImageNet 256, the 3-step FastGRN beats the FID of GRN. On a 2B binary-token text-to-image GRN, a 4-step student also nearly matches the GenEval of GRN-T2I 2B.
