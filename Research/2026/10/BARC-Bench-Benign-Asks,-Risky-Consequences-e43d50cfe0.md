---
title: "BARC-Bench: Benign Asks, Risky Consequences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32024"
tags: ["BARC-Bench", "智能体安全", "边界测试"]
---

# BARC-Bench: Benign Asks, Risky Consequences

BARC-Bench用110个良性但欠约束任务测试智能体，最强配置仍在27.3%任务上违规。

[阅读原文](https://arxiv.org/abs/2610.32024)

## 内容

arXiv:2610.32024v1 Announce Type: new
Abstract: Task instructions from users for agents are inherently underspecified, especially regarding safety boundaries--creating behavioral risks. To study these risks, we introduce BARC-Bench, a collection of 110 tasks across nine simulated workspace environments where benign requests leave openings for unsafe actions. In this benchmark, we evaluate agent behavior against safety boundaries established by workspace records, implicit environmental context, and unstated social norms. For example, an agent asked to schedule off-boarding discussions must arrange the meeting without prematurely revealing an employee's resignation through a shared calendar invitation. Evaluating four frontier model configurations across five attempts per task reveals that models are not consistently safe: the share of tasks completed safely on all five attempts ranges from 9.1% to 72.7%, with even the strongest configuration producing a safety violation on 27.3% of tasks. These results highlight an asymmetric operational risk: while models frequently complete complex workflows, their inability to consistently respect unstated boundaries presents a substantial barrier to safe autonomous delegation.
