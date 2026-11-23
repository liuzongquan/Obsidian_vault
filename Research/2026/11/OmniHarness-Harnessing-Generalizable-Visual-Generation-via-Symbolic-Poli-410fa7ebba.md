---
title: "OmniHarness: Harnessing Generalizable Visual Generation via Symbolic Policy Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.16057"
tags: ["OmniHarness", "符号策略", "视觉生成"]
---

# OmniHarness: Harnessing Generalizable Visual Generation via Symbolic Policy Learning

提出OmniHarness通过符号策略学习复用经验，在六个视觉生成基准上评测，ComfyBench创意任务解决率达95.0%。

[阅读原文](https://arxiv.org/abs/2609.16057)

## 内容

arXiv:2609.16057v2 Announce Type: replace-cross
Abstract: Unified multimodal large language models and multi-agent systems have advanced visual generation. However, several limitations remain. (1) Experience acquisition is typically reactive, occurring only in response to downstream tasks. (2) Accumulated knowledge varies in relevance and reliability, making efficient and effective reuse challenging. To address these limitations, we introduce OmniHarness, a framework for generalizable visual generation via symbolic policy learning. Before downstream objectives are specified, self-directed inquiry autonomously generates and executes practice tasks, with selection guided by capability novelty and the current competence frontier. Verified workflows are abstracted into symbolic policies that encode experience for task families. Symbolic retrieval searches workflow metadata in stages rather than full parameterized workflows, using reliability tiers to prioritize reliable knowledge. Execution feedback updates these policies after each task, guiding subsequent retrieval and reuse while model parameters remain fixed. Experiments across six benchmarks demonstrate strong performance and generalizable visual generation capabilities. On ComfyBench's Creative tasks, OmniHarness achieves a 95.0% resolve rate, exceeding the strongest baseline by 27.5 percentage points.
