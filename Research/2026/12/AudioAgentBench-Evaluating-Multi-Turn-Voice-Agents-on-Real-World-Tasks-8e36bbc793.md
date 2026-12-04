---
title: "AudioAgentBench: Evaluating Multi-Turn Voice Agents on Real-World Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04598"
tags: ["AudioAgentBench", "语音Agent", "多轮评测"]
---

# AudioAgentBench: Evaluating Multi-Turn Voice Agents on Real-World Tasks

AudioAgentBench用221轮固定音频轨迹评测7个实时语音智能体，动作轮工具调用准确率最高61.4%。

[阅读原文](https://arxiv.org/abs/2612.04598)

## 内容

arXiv:2612.04598v1 Announce Type: new
Abstract: Realtime voice agents increasingly support appointment scheduling, grocery orders, and event planning. Reliable deployment requires accurate listening, grounded tool use, state tracking, knowledge base access, and recovery from user corrections. Existing benchmarks often score final database state or per-call tool accuracy, obscuring cascading errors. We introduce AudioAgentBench, a fixed-trace benchmark with six multi-turn tasks, 221 turns of prerecorded audio, golden tool calls, tool schemas, knowledge bases, and matched TTS and human-recorded variants. Fixed audio traces enable reproducible turn-level evaluation across tool use, state tracking, ambiguity handling, knowledge grounding, and instruction following. An LLM judge compares model outputs against golden tool calls, task state, and knowledge bases, using realignment and penalty absorption to avoid double-counting cascading errors. We evaluate seven realtime voice agent systems across 420 continuous session runs. The top model achieves an 80.3% average pass rate, but the top four models have overlapping 95% confidence intervals, and no model leads on more than two tasks. Across 408 runs and 14,907 judged turns, tool use accuracy on action-bearing turns peaks at 61.4% and drops to 32.3% on a confusable-name scheduling task. Errors cascade by up to 3.15x in stateful tasks, and tool use accuracy on a 30-turn grocery task falls by 40.5 percentage points between halves. Scoring only action-bearing turns reduces apparent tool use accuracy by 22-44 percentage points across models. Additional text/ASR and open-weight audio baselines also exhibit an action bottleneck. AudioAgentBench identifies action, state, and recovery failures that final success metrics obscure.
