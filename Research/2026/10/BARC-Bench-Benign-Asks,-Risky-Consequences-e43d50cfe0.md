---
title: "BARC-Bench: Benign Asks, Risky Consequences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32024"
tags: ["BARC-Bench", "Agent安全", "隐式边界"]
---

# BARC-Bench: Benign Asks, Risky Consequences

论文提出含 110 个良性请求的 BARC-Bench，四款前沿模型配置五次全部安全完成的任务占比仅 9.1%-72.7%。

[阅读原文](https://arxiv.org/abs/2610.32024)

## 内容

arXiv:2610.32024v1 Announce Type: new
Abstract: Task instructions from users for agents are inherently underspecified, especially regarding safety boundaries--creating behavioral risks. To study these risks, we introduce BARC-Bench, a collection of 110 tasks across nine simulated workspace environments where benign requests leave openings for unsafe actions. In this benchmark, we evaluate agent behavior against safety boundaries established by workspace records, implicit environmental context, and unstated social norms. For example, an agent asked to schedule off-boarding discussions must arrange the meeting without prematurely revealing an employee's resignation through a shared calendar invitation. Evaluating four frontier model configurations across five attempts per task reveals that models are not consistently safe: the share of tasks completed safely on all five attempts ranges from 9.1% to 72.7%, with even the strongest configuration producing a safety violation on 27.3% of tasks. These results highlight an asymmetric operational risk: while models frequently complete complex workflows, their inability to consistently respect unstated boundaries presents a substantial barrier to safe autonomous delegation.
