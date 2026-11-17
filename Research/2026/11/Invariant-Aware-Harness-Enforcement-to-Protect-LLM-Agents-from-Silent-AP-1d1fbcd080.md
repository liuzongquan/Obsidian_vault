---
title: "Invariant-Aware Harness Enforcement to Protect LLM Agents from Silent API Failures"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20595"
tags: ["SilentGuard", "API静默失败", "不变量"]
---

# Invariant-Aware Harness Enforcement to Protect LLM Agents from Silent API Failures

论文提出SilentGuard在harness层按不变量拦截静默API失败，7个开源模型错误率从74.0%降至1.7%。

[阅读原文](https://arxiv.org/abs/2611.20595)

## 内容

arXiv:2611.20595v1 Announce Type: new
Abstract: LLM agents answer questions by calling APIs and trusting the results. An API can fail silently. It ignores part of a request, such as a misnamed filter, yet returns HTTP 200 and a plausible but wrong result. Current fixes, such as checklists, reviewer models and LLM judges, ask the model to catch it. But models often see the problem and answer anyway. We present SilentGuard, which moves the decision from the model to the harness running tool calls. It tests each result against invariants that any correct API must satisfy and withholds values that break one. We find silent failures in 11 of 15 public research APIs, with counts inflated up to 691 times. Current fixes leave over 70% of answers wrong, and agents report 77.4% of counts a judge flags. Across 7 open models, SilentGuard cuts wrong answers on its target faults from 74.0% to 1.7%, with no loss on fault-free tasks. On three frontier models they fall from 70.2% to 0.5%. A warning from the same check leaves 70.1% wrong, so enforcement is the key. On new fault types, the harness alone cuts wrong answers from 61.1% to 24.5%. It avoids wrong answers by abstaining rather than recovering.
