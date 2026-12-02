---
title: "Measuring Session State Recovery for Crashed LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00477"
tags: ["Agent崩溃恢复", "会话快照", "TauBench"]
---

# Measuring Session State Recovery for Crashed LLM Agents

向TauBench与AppWorld中的Agent注入崩溃，恢复对话快照可无损续跑，否则多耗22-25% token。

[阅读原文](https://arxiv.org/abs/2612.00477)

## 内容

arXiv:2612.00477v1 Announce Type: new
Abstract: When an LLM agent's session crashes, resuming it requires restoring part of its state, but which state, and how completely it must be preserved, has not been systematically measured. We inject crashes into agents on two tool-calling benchmarks, TauBench and AppWorld, under a self-hosted inference configuration verified to be deterministic, and resume each crashed agent with and without a conversation snapshot. Crashes occur at LLM call boundaries, and tool results that reach the platform are persisted and delivered on resume. Under these conditions, restoring a conversation snapshot that includes tool results recovers losslessly at every crash depth, reproducing each uninterrupted run's outcome, token count, and sequence of LLM calls. Without it, recovery passes 78% of TauBench and 95% of AppWorld runs and costs 22--25% more tokens when it succeeds, with the cost growing the later in the task the crash occurs. Most of that cost is re-work, as the resumed agent repeats what its predecessor had already done. Its failures stem from information that existed only in the lost dialogue rather than from a world the crashed agent had modified, and resetting the world does not help. On tasks that fail even without a crash, a history-free restart sometimes succeeds, by abandoning the failing trajectory. A VM snapshot also recovers faithfully, but its correctness advantage at the crash boundary depends on when tool results are persisted rather than on the snapshot mechanism. What it preserves beyond the conversation is work never recorded in a tool result, which a conversation snapshot must usually re-execute. Whether conversation-level recovery suffices is therefore a property of the workload, in particular of whether its work state lives outside the agent.
