---
title: "Reject, Remember, Retry: Why Multi-Turn Attackers Should Remember Their Mistakes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.31937"
tags: ["R3", "多轮越狱", "非对称记忆"]
---

# Reject, Remember, Retry: Why Multi-Turn Attackers Should Remember Their Mistakes

R3让多轮越狱攻击者基于压缩状态记忆失败原因，目标只见当前上下文，在六个模型上ASR@5最高提升53%。

[阅读原文](https://arxiv.org/abs/2610.31937)

## 内容

arXiv:2610.31937v2 Announce Type: replace
Abstract: Existing multi-turn jailbreak attackers condition on the same conversation history as the target. We introduce $R^3$ (Reject, Remember, Retry), a black-box multi-LLM framework in which the attacker conditions on a compact state rather than the raw transcript. Turns that fail to raise the attack risk score are removed from the target's context but remembered by the attacker, together with the reason for failure. We call this asymmetric memory. Across two benchmarks and six target LLMs, $R^3$ outperforms state-of-the-art baselines by up to 53% in ASR@5 under matched query budgets, and a low-capacity attacker with $R^3$'s state is able to outperform high-capacity attackers without it by up to 34% in ASR@5. Ablations attribute most gains to remembering rejected turns, and the risk score acts as a coarse threshold rather than a progress measure.
