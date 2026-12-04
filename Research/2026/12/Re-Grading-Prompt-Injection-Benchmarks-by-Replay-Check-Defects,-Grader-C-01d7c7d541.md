---
title: "Re-Grading Prompt-Injection Benchmarks by Replay: Check Defects, Grader Choice, and the Decisions Built on Them"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04580"
tags: ["提示注入", "基准重评", "评分器"]
---

# Re-Grading Prompt-Injection Benchmarks by Replay: Check Defects, Grader Choice, and the Decisions Built on Them

重放两个提示注入基准并独立校验攻击目标，发现状态类判定基本成立，LLM裁判可能把正常动作计为攻击。

[阅读原文](https://arxiv.org/abs/2612.04580)

## 内容

arXiv:2612.04580v1 Announce Type: cross
Abstract: Security benchmarks for AI agents report how often attacks succeed, and graders decide whether each attack worked. We ask whether those verdicts survive independent evidence of the attacker's intended effect, and whether stricter checking changes the decisions built on them. We make three contributions. First, we systematize what security graders inspect, from an agent's words to an attributable effect, and we place published same-item grader contrasts on that ladder. Second, we replay the released episodes of two prompt-injection benchmarks written by different groups in their own simulators, and we audit their verdicts against independent specifications of each attacker goal. Third, we evaluate the benchmarks' graders, existing audits and language-model judges against decisions fixed in advance. State-based verdicts mostly survive, though several native checks test less than the goal demands. Under state- and trace-based graders, no pre-declared decision change holds up: the apparent changes are near ties, threshold crossings or crash accounting. A language-model judge reverses one defense choice by counting attempts and legitimate actions as attacks; even that reversal is not significant once shared user tasks are accounted for.
