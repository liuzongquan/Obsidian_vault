---
title: "Continued Training of Continuous Language Flows with Token Identity Squared Supervision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.07721"
tags: ["TIBF", "扩散语言模型", "Brier损失"]
---

# Continued Training of Continuous Language Flows with Token Identity Squared Supervision

提出TIBF用Brier损失直接监督token身份，OWT上Gen.PPL达34.87优于连续MSE与CE基线。

[阅读原文](https://arxiv.org/abs/2611.07721)

## 内容

arXiv:2611.07721v2 Announce Type: replace-cross
Abstract: Diffusion and flow models have recently been extended to language modeling, generating text through continuous denoising in token embedding spaces. Pretrained models provide token representations and contextual prediction capabilities, but improving generation with limited additional training requires an appropriate connection between supervision and continuous generation. When continuous predictions are formed by weighting token embeddings with predicted probabilities, different probability distributions can yield the same vector and are therefore indistinguishable under a continuous reconstruction objective based on mean squared error (MSE). We propose Token Identity Brier Flow (TIBF) to apply squared supervision directly to token identities. TIBF fixes token embeddings, combines network scores with token-matching scores under a Gaussian observation model, supervises token probabilities using the Brier loss, and uses probability-weighted embeddings for continuous generation. We show that, for fixed token embeddings, the squared error in token posterior prediction controls the squared errors of the continuous denoising prediction and the flow velocity. A risk decomposition separates uncertainty inherent in the observation from posterior fitting error, motivating continued training that preserves pretrained embeddings and focuses on probability prediction. From common pretrained initializations and under matched continuation budgets, TIBF achieves mean Gen.PPL values of 34.87 on OWT and 80.08 on LM1B, outperforming continuous-MSE and CE controls. Further evaluations show improvements across multiple sampling budgets. Code is available at https://github.com/Jiangjiawei-kust/TIBF.
