---
title: "Correct Answers from Insufficient Histories: A Controlled Study of Agent Memory Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11840"
tags: ["智能体记忆评测", "证据充分性", "Qwen3-32B"]
---

# Correct Answers from Insufficient Histories: A Controlled Study of Agent Memory Evaluation

用可执行设备日志区分参考一致与证据充分，Qwen3-32B在203个不足历史实例中误配87次、仅7次弃答。

[阅读原文](https://arxiv.org/abs/2611.11840)

## 内容

arXiv:2611.11840v1 Announce Type: new
Abstract: An answer can match the reference for a complete agent history even when the reader's visible history does not determine it. We study this distinction using executable device logs. Our protocol separates reference agreement, certified evidence sufficiency, and context-appropriate behavior. Insufficiency requires two legal histories yielding byte-identical visible contexts but different answers; public chronology and query cutoffs certify sufficient prefixes. On 80 confirmation histories, Qwen3-32B matches 87 hidden references among 203 insufficient raw-prefix instances, with only seven appropriate abstentions. A fixed-input DeepSeek-V4-Flash replication matches 85 and abstains on 21 of the same 203 instances. Each reader makes 1,600 requests. Compact CSV's estimated appropriateness effects remain inconclusive: +3.16 percentage points, clustered 95% interval [0.00,6.57], for Qwen and +2.46, [-1.84,6.94], for DeepSeek. A separate held-out judge study achieves 99.38% correctness but retains support errors and truncations; a deterministic baseline solves all constructed cases. These results support an evaluation diagnosis across two hosted reader configurations, not gains for a general memory system or natural-language evidence assessment.
