---
title: "AgentRisk: automation is not intent, measuring how fraud models fail legitimate AI shopping agents"
source: "Hugging Face Forums"
category: "英文社区"
score: 74
published: "2026-10-29T04:39:07+08:00"
link: "https://discuss.huggingface.co/t/agentrisk-automation-is-not-intent-measuring-how-fraud-models-fail-legitimate-ai-shopping-agents/191160"
tags: ["AgentRisk", "购物Agent", "欺诈模型"]
---

# AgentRisk: automation is not intent, measuring how fraud models fail legitimate AI shopping agents

作者发布 AgentRisk 预印本基准，对比 Legacy 与 AgentGate 两种策略评估合法 AI 购物 Agent 被风控误判情况，并公开 18 行结果数据。

[阅读原文](https://discuss.huggingface.co/t/agentrisk-automation-is-not-intent-measuring-how-fraud-models-fail-legitimate-ai-shopping-agents/191160)

## 内容

Hi everyone, I am Rishabh. Here is a problem I keep coming back to: AI shopping agents now buy things on behalf of real people, and fraud models keep flagging them. To a fraud model, an agent looks like a bot: fast, systematic, no human hesitation. But automation is not intent. A legitimate agent completing a real purchase is not fraud, and every false decline is a real customer losing a real order.

AgentRisk is my attempt to measure that failure properly.

What it is:

* A benchmark for fraud-model behavior on legitimate AI shopping agents, comparing two policies (Legacy and AgentGate) across 9 session classes.
* Results only, 18 rows, CC BY 4.0. No sessions, no real user data.
* A demo Space where you can explore the full results table.

The tradeoff is real and it is the interesting part: AgentGate fixes the verified-agent problem, but hijack stopping drops from 96.1% to 70.2%. Fixing one failure mode costs you on another, and that tension is exactly what the benchmark is for.

Honest scope: this is a simulated benchmark and a preprint, not peer-reviewed work, and the public data is a starting point for discussion and replication, not a verdict on any vendor.

Try it:

* Dataset: [RishabhPande/agentrisk · Datasets at Hugging Face](https://huggingface.co/datasets/RishabhPande/agentrisk)
* Code: [GitHub - RishabhPande/agentrisk: Benchmark and code for 'Automation Is Not Intent': fraud models vs. legitimate AI shopping agents. · GitHub](https://github.com/RishabhPande/agentrisk)

The demo Space sits in the AgentRisk collection on my profile. If you work on agent safety, fraud, or evals, I would love your take: where does this failure mode show up in your systems, and what would you add to the benchmark? The writeup is in progress, and feedback here will shape it.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/agentrisk-automation-is-not-intent-measuring-how-fraud-models-fail-legitimate-ai-shopping-agents/191160)
