---
title: "Empirical Analysis of Decoding Biases in Masked Diffusion Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2508.13021"
tags: ["掩码扩散模型", "解码偏差", "Uncode"]
---

# Empirical Analysis of Decoding Biases in Masked Diffusion Models

揭示掩码扩散模型基于不确定性的解码存在刚性边界与平凡token偏差，提出Uncode校准，七个基准提升超7%。

[阅读原文](https://arxiv.org/abs/2508.13021)

## 内容

arXiv:2508.13021v4 Announce Type: replace
Abstract: Masked Diffusion Models (MDMs) have recently emerged as a promising non-autoregressive paradigm for sequence generation. However, their performance is highly sensitive to the choice of decoding strategy. In this work, we reveal that prevalent uncertainty-based decoding strategies induce two decoding biases in MDMs: rigid boundary bias and trivial token bias. These biases limit the model's reasoning ability and ultimately degrade generation quality. To address these challenges, we propose UNmasking Calibration for DecOding DEbiasing (Uncode), a decoding calibration framework that regularizes uncertainty-based decoding by incorporating two complementary priors to shape global decoding trajectories and promote content informativeness. Extensive experiments on three advanced MDMs across seven reasoning- and planning-intensive benchmarks demonstrate that Uncode consistently outperforms existing decoding strategies by more than 7%, while achieving performance comparable to autoregressive models of similar parameter scales. The code is publicly available at https://github.com/NEUIR/Uncode.
