---
title: "An Investigation of Model Coherence: Narrow Finetunes Contradict Themselves Under Resampling"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 76
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12129"
tags: ["模型一致性", "重采样矛盾", "窄微调"]
---

# An Investigation of Model Coherence: Narrow Finetunes Contradict Themselves Under Resampling

提出175题重采样矛盾度量检测模型不一致性，发现窄微调模型存在身份混淆与自省失败等问题。

[阅读原文](https://arxiv.org/abs/2610.12129)

## 内容

arXiv:2610.12129v1 Announce Type: new
Abstract: A large body of research measures model coherence based on output variance without adequately considering competing causes. We identify two such causes, ambiguity and indifference, and we introduce a set of 175 questions where contradicting answers cannot easily be explained by either. We then measure incoherence in terms of contradictions when resampling answers to the same question. In contrast to other methods our metric has high specificity, and only ranks models as incoherent when the issues are glaring. Even so, we find narrow finetunes score poorly. Inspecting inconsistencies flagged by our method, we find that model organisms from the literature display severe issues such as identity conflation, introspection failures and rationalizations. These findings suggest that the pathologies induced by narrow finetuning may limit what these models can tell us about coherent misaligned behaviour.
