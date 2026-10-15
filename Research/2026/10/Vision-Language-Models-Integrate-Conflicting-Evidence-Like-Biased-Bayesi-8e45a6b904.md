---
title: "Vision-Language Models Integrate Conflicting Evidence Like Biased Bayesian Observers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19407"
tags: ["视觉语言模型", "贝叶斯证据整合", "模态偏置"]
---

# Vision-Language Models Integrate Conflicting Evidence Like Biased Bayesian Observers

从贝叶斯视角建模VLM如何整合文本与图像证据，提出两参数线索组合模型，可预测VLM在未见输入退化组合下的偏好并迁移到新的不可靠形式。

[阅读原文](https://arxiv.org/abs/2610.19407)

## 内容

arXiv:2610.19407v1 Announce Type: new
Abstract: Vision-language models must reconcile conflicting text and images. Prior work has characterized the resulting behavior in terms of modality biases--e.g., a "blind faith in text"--but why preferences vary across models, domains, and input conditions remains unclear. We develop a predictive account from a Bayesian perspective, positing that VLMs combine conditionally independent evidence from each modality with prior beliefs, subject to modality-specific biases. The resulting two-parameter cue combination model accurately predicts VLM preferences under unseen combinations of input degradation and transfers to new forms of unreliability without refitting. Separating evidence strength from integration bias explains how VLMs can follow text even while weighting visual evidence more heavily, reconciling reports of text and vision dominance under a single combination rule.
