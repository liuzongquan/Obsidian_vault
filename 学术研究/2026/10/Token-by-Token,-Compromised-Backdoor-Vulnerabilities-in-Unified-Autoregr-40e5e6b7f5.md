---
title: "Token by Token, Compromised: Backdoor Vulnerabilities in Unified Autoregressive Models"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 81
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.19227"
tags: ["ToBAC", "后门攻击", "统一自回归"]
---

# Token by Token, Compromised: Backdoor Vulnerabilities in Unified Autoregressive Models

提出ToBAC首个统一自回归模型后门攻击，可跨模态触发，数据投毒对JanusPro成功率达63.1%。

[阅读原文](https://arxiv.org/abs/2605.19227)

## 内容

arXiv:2605.19227v2 Announce Type: replace-cross
Abstract: Unified autoregressive models (UAMs) are transformer models that generate text as well as image tokens within a single autoregressive pass. Shared parameters and a multimodal vocabulary simplify the training pipeline and facilitate flexible multimodal generation, yet might introduce new vulnerabilities. In particular, we are the first to show that this unified architecture enables multimodal backdoor attacks, where a trigger can propagate malicious effects across multiple output modalities. Specifically, we present the Token by Token Backdoor Attack (ToBAC), the first backdoor attack targeting UAMs, exploring both data-based and model-based poisoning strategies. We demonstrate that inconspicuous characters or even common words can be transformed into triggers that elicit harmful behavior in autoregressive image generation. ToBAC can jointly manipulate visual outputs and accompanying text, increasing the perceived authenticity of fabricated content. With model access, ToBAC enables attacks on the Liquid model in which a subtle word (e.g., "cool") induces modality-aligned brand promotion or ideological influence in 55% of generations. Without model access, ToBAC can be induced through data poisoning, achieving an average success rate of 63.1% against JanusPro. Our code is available at https://github.com/multimodal-ai-lab/ToBAC.
