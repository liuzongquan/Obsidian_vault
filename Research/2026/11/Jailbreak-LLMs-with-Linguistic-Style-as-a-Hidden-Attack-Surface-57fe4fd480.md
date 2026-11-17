---
title: "Jailbreak LLMs with Linguistic Style as a Hidden Attack Surface"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18601"
tags: ["语言风格", "越狱攻击", "DPO防御"]
---

# Jailbreak LLMs with Linguistic Style as a Hidden Attack Surface

论文发现语言风格重写可使同一有害目标攻击成功率相差数十倍，并提出风格感知DPO防御将ASR从86%降至19.5%。

[阅读原文](https://arxiv.org/abs/2611.18601)

## 内容

arXiv:2611.18601v1 Announce Type: new
Abstract: We show that linguistic style is a systematic and previously overlooked attack surface for LLM safety. Across a diverse taxonomy of styles and multiple state-of-the-art models, stylistic rewrites of identical harmful goals produce order-of-magnitude differences in Attack Success Rate (ASR), with some styles achieving up to 80\% ASR while others remain below 6\%. To exploit this vulnerability, we introduce a lightweight single-pass attack framework that combines a style-conditioned generator with a BERT-based style selector, achieving performance competitive with substantially more expensive multi-turn optimization methods. To understand why style affects safety behavior, we conduct mechanistic analysis on LLaMA-3.1-8B and find that stylistic rewrites disrupt refusal representations while preserving recoverable harmful intent, suggesting a distributed failure mode rather than a single refusal mechanism. Motivated by this finding, we develop a style-aware Direct Preference Optimization defense that reduces ASR from 86\% to 19.5\% while largely preserving utility. Together, our results establish linguistic style as a critical factor in adversarial robustness and provide both mechanistic insight and a practical defense.
