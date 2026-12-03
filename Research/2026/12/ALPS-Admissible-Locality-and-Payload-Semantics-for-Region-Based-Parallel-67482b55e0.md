---
title: "ALPS: Admissible Locality and Payload Semantics for Region-Based Parallel Mining"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 62
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03741"
tags: ["区域并行挖矿", "余额安全", "以太坊"]
---

# ALPS: Admissible Locality and Payload Semantics for Region-Based Parallel Mining

论文提出ALPS发送方局部性分配器，在以太坊与BNB链轨迹上验证同快照执行下的余额非负性与检索局部性权衡。

[阅读原文](https://arxiv.org/abs/2612.03741)

## 内容

arXiv:2612.03741v1 Announce Type: new
Abstract: Region-based parallel mining assigns transactions to independently validating regions. When regions read the same starting state and merge accepted updates, payload-based placement can split debits of one balance and produce a negative balance. This paper characterises balance-safe placement in that execution model and evaluates whether a sender-local allocator can improve token retrieval. It proves that guarded-key locality is necessary and sufficient for balance non-negativity under samesnapshot, additive-merge execution without cross-region coordination. ALPS enforces the stronger sender locality needed for account-wide Ethereum nonces and combines semantic distance, interaction cut, and historical-load control. The evaluation uses four Ethereum and BNB Smart Chain traces of 145,372 recorded on-chain direct calls. Across 24 static settings, ALPS lowered the interaction cut relative to balanced sender k-means in all settings; retrieval locality improved in 19, tied in two, and worsened in three. In a prospective 70/30 holdout, ALPS scanned 4,404 rows at 90.78% suffix recall, versus 8,312 rows at 88.46% for a causal METIS adaptation, while incurring a higher interaction cut (.592 versus .097) and load imbalance (1.534 versus 1.191). The results identify a balance-safe option for retrieval-oriented workloads whose scan savings justify the interaction, load, and allocation costs; they do not establish end-to-end latency gains.
