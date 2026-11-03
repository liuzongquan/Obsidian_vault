---
title: "Wrong but Useful: Trajectory Value Beyond Answer Correctness in Multi-Agent Messages"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.14375"
tags: ["轨迹价值", "多智能体消息", "错误答案"]
---

# Wrong but Useful: Trajectory Value Beyond Answer Correctness in Multi-Agent Messages

论文提出以固定整合器答对概率变化度量消息的“轨迹价值”，发现部分错误答案消息仍对接收方有帮助，较仅看正确性的规则提升1.61个百分点。

[阅读原文](https://arxiv.org/abs/2608.14375)

## 内容

arXiv:2608.14375v2 Announce Type: replace
Abstract: A solution can end with a wrong answer and still help another solver. In multi-agent reasoning, evaluating only a message's proposed answer can therefore miss its contribution to the receiver. We measure this contribution as trajectory value: the change in a fixed integrator's probability of answering correctly when a cached message is present rather than removed. Controlled replay across five benchmarks and two model families separates message effects from identical-input variation. The strongest evidence is for Gemma: in a pre-registered fresh-call re-test, 34 of 73 selected wrong-answer messages pass individual confirmation, exceeding control-calibrated upper bounds on expected false confirmations of 11.4--20.8. The finding is benchmark-dependent and the conservative criterion no longer passes without SciBench. A blinded two-author audit supports the selected answer labels, while neutral replacements show that the helpful effect is not explained solely by message length and position. On held-out replay blocks of the same problems, a message-specific removal rule improves accuracy over the strongest tested correctness-only rule by 1.61 percentage points [1.01, 2.25]. Post hoc analysis localizes most of this gap to pools containing no correct proposal. Evidence for gpt-oss is weaker, and the tested predictors do not establish a practical way to identify useful errors in advance. The results support measuring answer correctness and receiver benefit separately, with value understood as conditional on the message pool, receiver and generation format.
