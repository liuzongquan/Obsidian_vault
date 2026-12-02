---
title: "Stage-wise Attention-Guided Region Sequencing for Adversarial Attacks on Large Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.04356"
tags: ["SAGA", "LVLM对抗攻击", "注意力引导"]
---

# Stage-wise Attention-Guided Region Sequencing for Adversarial Attacks on Large Vision-Language Models

提出基于固定注意力图的分阶段区域攻击，在14个开源与闭源LVLM上取得更高攻击成功率，Gemini 3 Pro相对提升40%。

[阅读原文](https://arxiv.org/abs/2602.04356)

## 内容

arXiv:2602.04356v3 Announce Type: replace
Abstract: Targeted adversarial attacks on Large Vision-Language Models (LVLMs) test whether small image perturbations can steer model responses toward attacker-specified content. Under the standard L-infinity constraint, targeted attacks become a regional perturbation budget allocation problem: attack success depends not only on the perturbation objective, but also on which regions receive updates and in what order. Existing localized attacks improve over global perturbations but rely on stochastic spatial sampling, often updating weakly influential regions. We address this limitation through an attention-based analysis linking regional attention to adversarial sensitivity and examining how hotspot perturbations redistribute attention toward subsequent salient regions. These findings motivate attention-guided region sequencing, which begins from dominant hotspots and progressively moves the update support toward next-salient regions. Based on these principles, we propose Stage-wise Attention-Guided Attack (SAGA), a black-box region-sequencing framework that uses a fixed attention map from an open-source LVLM to guide perturbation updates without accessing target-model parameters, gradients, or attention maps. Across fourteen closed-source and open-source LVLMs, SAGA achieves state-of-the-art attack success rates and the best overall imperceptibility, with relative ASR gains of 40.0% on Gemini 3 Pro and 30.2% on DeepSeek V4.1 Flash over the strongest baseline for each target. It also reduces LPIPS by 13.8% relative to the best baseline on this metric. The source code is available at https://github.com/jaehyun-kwak/SAGA.
