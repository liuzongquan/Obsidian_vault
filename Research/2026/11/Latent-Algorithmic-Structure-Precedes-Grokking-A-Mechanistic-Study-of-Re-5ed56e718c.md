---
title: "Latent Algorithmic Structure Precedes Grokking: A Mechanistic Study of ReLU MLPs on Modular Arithmetic"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.23784"
tags: ["Grokking", "ReLU MLP", "模加法"]
---

# Latent Algorithmic Structure Precedes Grokking: A Mechanistic Study of ReLU MLPs on Modular Arithmetic

发现ReLU MLP在模加法上学到近似方波权重，用理想波形替换权重可把0.40%准确率提至95.8%。

[阅读原文](https://arxiv.org/abs/2603.23784)

## 内容

arXiv:2603.23784v2 Announce Type: replace-cross
Abstract: Grokking on modular addition has been characterized by sinusoidal representations in transformers and MLPs. We find that ReLU MLPs in our setting instead learn near-binary square-wave input weights, with intermediate values appearing only near sign-change boundaries, and output weights whose dominant Fourier phases satisfy $\phi\_{\mathrm{out}} \approx \phi\_a + \phi\_b$. These relations persist under label noise and even in models that do not grok. Using DFT-extracted frequencies and phases to replace learned weights with ideal square/cosine waves yields 95.8% accuracy from noisy models that achieve only 0.40%. This suggests that grokking sharpens an algorithm already encoded during memorization.
