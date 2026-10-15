---
title: "Diffusion-Based Auctions for Multi-Winner Banner Ads"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14473"
tags: ["扩散拍卖", "横幅广告", "机制设计"]
---

# Diffusion-Based Auctions for Multi-Winner Banner Ads

提出基于扩散模型的横幅广告拍卖框架，允许多个投标者共同胜出并影响展示图像，评估显示相对单赢家规则效率提升、分配单调且近似激励相容。

[阅读原文](https://arxiv.org/abs/2610.14473)

## 内容

arXiv:2610.14473v1 Announce Type: cross
Abstract: We propose a new framework for banner ad auctions, leveraging diffusion models to allow for multiple bidders to co-win a single banner ad opportunity, and in particular influence the ad shown on the banner depending on the strength of their bids, enabling a far richer outcome space compared to standard banner ad auctions, where there is a single winner who shows their ad. In our framework, the outcomes are images (what ad to show) and each bidder expresses their preferences over outcomes by declaring their value per unit of alignment between the image chosen by the mechanism and a textual description of their desired image. Our proposed mechanism combines the advertisers' bids and textual descriptions into a score that drives the reverse process of a diffusion model. This is used to sample a set of candidate images from which the welfare maximizing one is eventually chosen. Extensive experimentation evaluates our proposed mechanism around the following axes: (1) efficiency improvements of our allocation rule relative to the single-winner allocation rule; (2) monotonicity of our allocation rule; and (3) approximate incentive compatibility when combining our allocation rule with Myerson lemma-based or Clarke rule-based payments. Improvements along all these axes are shown with the number of Monte Carlo samples. Meanwhile, these benefits are attained while preserving the image quality.
