---
title: "Same Data, Different Bytes: Serialization-Invariant Integrity Checks for Agent-Published Datasets"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24916"
tags: ["数据完整性", "序列化不变", "DataFacts"]
---

# Same Data, Different Bytes: Serialization-Invariant Integrity Checks for Agent-Published Datasets

提出序列化不变的智能体数据标识方法，等效重编码下正确率较校验和基线高70.2个百分点。

[阅读原文](https://arxiv.org/abs/2610.24916)

## 内容

arXiv:2610.24916v1 Announce Type: cross
Abstract: Agent networks require reliable ways for requesting agents to verify where data is located, how it can be accessed, and whether the data received matches what the data owner made available. Checksum mismatches can reflect either altered content or serialization differences that preserve data equivalence under specified rules. Data identification mechanisms for agents, such as DataFacts, describe where data can be accessed and provide checksums for checking received data against published references. We propose a serialization-invariant identification method that assigns the same identifier to data representations equivalent under explicit rules. We use DataFacts as a case study, retaining its existing checksum alongside the proposed identifier. In a controlled agent study, we compare the proposed configuration with ordinary-tool and checksum baselines across equivalent re-encodings, altered content, and unavailable references. The study includes three model tiers from each of two providers. For equivalent re-encodings, the proposed configuration increased expected-outcome rates by 80.4 percentage points over the ordinary-tool baseline and by 70.2 percentage points over the checksum baseline. The proposed configuration also increased evidence-supported rejection of altered content by 3.5 percentage points over the checksum baseline. We contribute a serialization-invariant identification method with explicit equivalence rules, an integration approach illustrated through DataFacts, and an empirical evaluation against ordinary-tool and checksum baselines.
