---
title: "Can We Share Speech Data With Differential Privacy?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38236"
tags: ["语音匿名化", "差分隐私", "说话人嵌入"]
---

# Can We Share Speech Data With Differential Privacy?

比较拉普拉斯加噪与指数机制选择替代身份，发现加噪需极大隐私预算，机制选择在更小预算下达同等隐私。

[阅读原文](https://arxiv.org/abs/2611.38236)

## 内容

arXiv:2611.38236v1 Announce Type: cross
Abstract: We study whether speech can be shared with formal privacy guarantees. We present speaker anonymization mechanisms with local differential privacy, acting on the speaker embedding of a zero-shot TTS system: one adds calibrated Laplace noise, the other selects a surrogate identity from a public donor pool via the exponential mechanism. We find that additive noise requires prohibitively large privacy budgets, whereas selection reaches the same empirical privacy at far smaller budgets. Our analysis identifies practical operating points for differential privacy in speech, reveals worst-case acoustic identity leakage, and quantifies the impact of informed adversaries.
