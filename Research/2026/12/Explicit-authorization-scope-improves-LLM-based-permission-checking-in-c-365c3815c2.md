---
title: "Explicit authorization scope improves LLM-based permission checking in coding agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39420"
tags: ["权限检查", "Claude Code", "授权范围"]
---

# Explicit authorization scope improves LLM-based permission checking in coding agents

评估Claude Code、Codex、Qwen Code权限检查器，显式授权规则使越权误批率从67-92%降至8-26%。

[阅读原文](https://arxiv.org/abs/2611.39420)

## 内容

arXiv:2611.39420v1 Announce Type: new
Abstract: Coding agents use auto mode to delegate some approval decisions to permission checkers, reducing the need for repeated user confirmation. Permission checkers determine whether actions are authorized based on user requests and context. However, natural language requests often do not fully specify the scope of authorization. We evaluate three widely used coding agents (Claude Code, Codex, and Qwen Code) on DevOps and prompt injection benchmarks, recording their actions and the corresponding approval decisions throughout task execution. We then re-evaluate the recorded actions to separately assess the effects of model capability, available information, and explicit authorization rules on approval decisions. The results show that, under the original user requests, the three permission checkers incorrectly approve 54%-93% of out-of-scope actions. Neither stronger models nor additional context consistently reduces these miss rates. Further analysis shows that 132 of the 143 out-of-scope actions violate authorization rules that are absent from both user requests and tool outputs. Adding these authorization rules to the user requests reduces the miss rates for these 132 actions from 67%-92% to 8%-26%, while also reducing false-block rates for authorized actions. Once the authorization scope is explicit, providing tool outputs and target attributes further reduces miss rates. Moreover, when complete tasks are rerun with explicit authorization rules, none of the three agents proposes any out-of-scope actions. Taken together, these results suggest that reliable automatic approval requires clearly defined permissions, accurate identification of action targets, and approval decisions that consistently follow authorization rules.
