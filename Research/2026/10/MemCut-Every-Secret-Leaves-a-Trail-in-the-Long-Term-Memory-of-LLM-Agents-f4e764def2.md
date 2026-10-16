---
title: "MemCut: Every Secret Leaves a Trail in the Long-Term Memory of LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21405"
tags: ["MemCut", "记忆遗忘", "隐私"]
---

# MemCut: Every Secret Leaves a Trail in the Long-Term Memory of LLM Agents

提出MemCut基准评测LLM Agent按用户请求遗忘的能力，456个秘密带完整证据链，现有删除基线仍有39-76%残留可恢复。

[阅读原文](https://arxiv.org/abs/2610.21405)

## 内容

arXiv:2610.21405v1 Announce Type: new
Abstract: Long-term memory has become a crucial component of large language model (LLM) agents, with most research focusing on retrieving relevant information accurately and efficiently. However, a dependable memory system must also forget sensitive user data upon request. To evaluate this capability, we introduce MemCut, a systematic benchmark for user-requested forgetting. Its 456 hand-designed secrets in long-horizon conversations have fully annotated evidence trails to test recovery after deletion, including from messages that never state the secrets directly. We propose two recovery metrics. Native recovery measures reader success through the system's retrieval, whereas residual recovery measures the same reader's success when directly given surviving objects traced to annotated disclosures or evidence. We establish three reference deletion baselines to test how far existing retrievers and write models support forgetting across five memory designs and four LLMs. Disclosure removal reduces native recovery far more than residual recovery. LLM-guided deletion of ten additional turns from twenty retrieval candidates leaves 39-76% residual recovery. Subset sweeps (144 facts, three systems, two models) show that widening the pool at a fixed budget reduces residual recovery more than deleting all original candidates. These sweeps identify candidate coverage as a bottleneck in the reference baselines.
