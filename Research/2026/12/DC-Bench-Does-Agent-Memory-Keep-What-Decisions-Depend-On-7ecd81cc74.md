---
title: "DC-Bench: Does Agent Memory Keep What Decisions Depend On?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01503"
tags: ["DC-Bench", "智能体记忆", "决策关键信息"]
---

# DC-Bench: Does Agent Memory Keep What Decisions Depend On?

发布DC-Bench，含800对轨迹检验智能体记忆是否保留决策关键信息；现有方法最佳配对准确率仅57.5%与27.9%，DC-Ledger提升至64.6%与37.5%。

[阅读原文](https://arxiv.org/abs/2612.01503)

## 内容

arXiv:2612.01503v1 Announce Type: new
Abstract: LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation. We call this information decision-critical when changing its value changes the correct next action while the task and current observation remain fixed. Existing memory benchmarks evaluate information recovery or task execution, but do not systematically check whether changing the earlier information being tested changes the correct next action. We introduce the Decision-Critical Memory Benchmark (DC-Bench), containing 800 trajectory pairs across eight domains spanning web, desktop, mobile, and tool use. Each pair differs locally in earlier information but shares the same task and current observation, while requiring different next actions. We evaluate information recoverability (L1) through a fixed reader and decision use (L2) through a fixed policy, testing whether the same memory supports recovery of decision-critical information and correct action selection. Paired accuracy requires correct responses for both trajectories, so a default response that succeeds in only one receives no credit. We evaluate 12 existing methods covering rule-based history retention, in-context memory, and external memory. Their best paired accuracies are 57.5% at L1 and 27.9% at L2. We also introduce DC-Ledger, a training-free in-context memory method that selects ledger fields by reasoning about how different values would change the correct action. It achieves 64.6% at L1 and 37.5% at L2, outperforming the evaluated existing methods at both levels.
