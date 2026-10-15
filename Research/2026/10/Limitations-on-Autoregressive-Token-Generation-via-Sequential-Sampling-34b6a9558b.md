---
title: "Limitations on Autoregressive Token Generation via Sequential Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14615"
tags: ["顺序采样器", "自回归生成", "隐蔽信道"]
---

# Limitations on Autoregressive Token Generation via Sequential Sampling

研究自回归token生成，证明k比特状态的顺序采样器可被约O(2^k)开销的无状态采样器模拟、插值采样强于固定顺序顺序采样，且小状态顺序采样器无法建立特定隐蔽密码信道。

[阅读原文](https://arxiv.org/abs/2610.14615)

## 内容

arXiv:2610.14615v1 Announce Type: cross
Abstract: We study autoregressive token generation through the notion of sequential samplers: A circuit that samples the next symbol only given the previous ones and possibly a small amount of state. We show that (1) a sequential sampler with $k$ bits of state can be simulated by a stateless one at a roughly $O(2^{k})$ size overhead; (2) efficient insertional sampling (Stern, Chan, Kiros, Uszkoreit, ICML 2019) is more powerful than efficient sequential sampling in any fixed order; (3) sequential samplers with small state cannot establish certain forms of covert cryptographic channels. Result (1), together with the pseudoentropy vs. sequential sampleability duality of Vadhan and Zheng (STOC 2012), characterizes efficient sequential sampleability with small state. Result (3) provides a potential safety mechanism against subliminal coordination among malicious LLM agents.
