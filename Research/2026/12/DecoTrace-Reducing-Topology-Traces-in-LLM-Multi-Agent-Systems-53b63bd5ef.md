---
title: "DecoTrace: Reducing Topology Traces in LLM Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01744"
tags: ["DecoTrace", "多智能体拓扑", "隐私泄露"]
---

# DecoTrace: Reducing Topology Traces in LLM Multi-Agent Systems

提出免训练协议DecoTrace，通过合并状态、替换消息与随机排序降低多智能体执行轨迹的拓扑泄露；CIA的AUC下降11.8至31.4点。

[阅读原文](https://arxiv.org/abs/2612.01744)

## 内容

arXiv:2612.01744v1 Announce Type: new
Abstract: Execution traces from LLM multi-agent systems can reveal hidden communication topologies. We introduce DecoTrace, a training-free protocol that reduces source, path, and order traces without modifying the collaboration graph. In one model call, each worker produces role-specific local work, a successor state, and a final contribution. DecoTrace merges incoming states without sender labels, replaces propagated states rather than appending message histories, and randomly permutes final contributions to decouple presentation order from execution order. This weakens inference based on correlations among intermediate outputs and sender cues in received messages. We evaluate CIA and WebWeaver on MMLU, GSM8K, SVAMP, and HumanEval across models and topologies. For CIA, we compare reasoning outputs extracted from the unprotected system's public responses with anonymous worker contributions supplied directly to the attacker under DecoTrace; AUC decreases by 11.8--31.4 percentage points. For WebWeaver, which observes messages received by a compromised worker, we adapt its decoding to merged states; local source-recovery F1 decreases by 10.3--51.0 percentage points and global graph-recovery F1 by 2.2--17.9 percentage points. A task-adapted variant also maintains distributed question-answering performance on HotpotQA. The results support reducing topology leakage by controlling communication content and release order.
