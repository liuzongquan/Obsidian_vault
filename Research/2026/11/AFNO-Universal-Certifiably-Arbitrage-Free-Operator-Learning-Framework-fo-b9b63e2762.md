---
title: "AFNO: Universal Certifiably-Arbitrage-Free Operator Learning Framework for European Call-Price Surfaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12899"
tags: ["AFNO", "无套利", "神经算子"]
---

# AFNO: Universal Certifiably-Arbitrage-Free Operator Learning Framework for European Call-Price Surfaces

提出可证明无套利的神经算子框架AFNO，并证明标准神经算子可输出违反静态无套利的曲面上。

[阅读原文](https://arxiv.org/abs/2611.12899)

## 内容

arXiv:2611.12899v1 Announce Type: cross
Abstract: Neural operators (NOs) have been introduced as deep learning-powered solutions to the computational bottleneck of solving families of problems. Once trained, an NO can rapidly output approximate solutions, avoiding the need to rerun classical solvers. However, standard NO architectures cannot guarantee static no-arbitrage when predicting European call-price surfaces from market or model features and, as we verify experimentally, can yield negative PnL in downstream trading tasks.
We introduce a certifiably arbitrage-free (AF) and universal encoder-decoder NO framework, continuously mapping inputs from a reproducing kernel Hilbert space (RKHS) $\mathcal{H}$ over any fixed subset of $[0,\infty)^2$ to a convex combination of arbitrage-free European call-price surfaces by continuously solving an approximate nearest-neighbour problem. We show that a nearest arbitrage-free correction of an unconstrained predicted surface need not exist, implying that no-arbitrage cannot, in general, be restored through post-processing. Further, we show that standard NOs, such as the FNO and certain encoder-decoder NOs, admit parameter configurations whose outputs violate static no-arbitrage. Thus, out-of-the-box NOs generally cannot be certifiably restricted to arbitrage-free configurations, but may only be guided towards them through PINN-type regularization during training.
