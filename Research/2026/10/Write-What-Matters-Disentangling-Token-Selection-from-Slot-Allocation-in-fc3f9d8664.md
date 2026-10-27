---
title: "Write What Matters: Disentangling Token Selection from Slot Allocation in Recurrent Memory"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34180"
tags: ["循环记忆", "槽位分配"]
---

# Write What Matters: Disentangling Token Selection from Slot Allocation in Recurrent Memory

论文提出因子化写入路由FWR，将“是否写入”与“写入几个槽”解耦，在合成长上下文任务上观察到随信息密度反转的写入策略效果差异。

[阅读原文](https://arxiv.org/abs/2610.34180)

## 内容

arXiv:2610.34180v1 Announce Type: new
Abstract: Long-sequence models must retain earlier information. Full attention keeps all past tokens but grows expensive, and recurrent-memory models compress history into fixed slots for linear-time processing. Limited capacity makes writes consequential: distractors can interfere with useful content, while skipped evidence cannot be recalled. Existing multi-slot memories write every token to the same number of slots, merging whether to store it with how many slots to update. We introduce Factorized Write Routing (FWR), which first keeps or skips each token and then chooses a fixed or token-adaptive number of slots. Queries still read all slots. Across ten seeds on two synthetic tasks that query facts after long contexts, we observe a density-dependent reversal. With four slots per write, long-context accuracy favors always writing on dense Feature Recall (0.472 vs 0.337), but learned selective writing on sparse-fact Passkey (0.222 vs 0.048). The tested adaptive rule underperforms fixed allocation under the learned gate on both tasks. A diagnostic oracle given fact labels unavailable at deployment reaches 0.372 on Passkey, showing headroom in filtering distractors. The results suggest avoiding missed writes in information-dense contexts and filtering distractors when they dominate.
