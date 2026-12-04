---
title: "Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06122"
tags: ["Drift Monitor", "漂移检测", "advisor调用"]
---

# Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts

微调3.35B模型给Agent会话漂移打分，仅高漂移时调用强模型，AUROC由0.552升至0.960。

[阅读原文](https://arxiv.org/abs/2612.06122)

## 内容

arXiv:2612.06122v1 Announce Type: cross
Abstract: Cheaper language-model agents are capable but drift more: they wander from what the user asked while still producing plausible work. Asking a smarter model to review every step costs more than the agent, so the cheap agent usually runs unwatched. We fine-tune a 3.35B open model, tiny-aya-global, to read an agent session from outside and emit one digit for how far the work has drifted from the request. Its digit probabilities give a 0-100 score; above a threshold, a stronger advisor model is called. Training data pairs each of 16 drift patterns with a near-identical on-course twin that differs only in what the user authorised, rendered at six levels of visibility, plus 1,902 recorded real sessions, 90,365 rows in all. On 770 held-out real sessions, AUROC rises from 0.552 to 0.960 and false alarms on clean steps fall from 100% to 5.4%. Given the same prompt, two frontier models raise 5-6 times more false alarms at equal recall. On a live agent (256 sessions, 6 of 16 tasks unseen), the monitor-gated advisor removes every unrequested file the agent left behind (2.48 per session to 0) and raises task checks passing from 84% to 99%, using 29% of the advisor calls of per-turn review on drifting sessions and 2% on clean ones. We report where it fails: deletions, agents that refuse correction, and drift inside a requested file.
