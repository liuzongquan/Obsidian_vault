---
title: "How Much Can Tool Calls Reveal About You? Privacy Leakage from Tool-Call Traces"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41885"
tags: ["PrivacyTrace", "MCP工具调用", "用户画像推断"]
---

# How Much Can Tool Calls Reveal About You? Privacy Leakage from Tool-Call Traces

构建隐私基准PrivacyTrace，发现MCP工具调用轨迹可支撑26.25%成功率的用户画像推断，高于先验猜测的17.97%。

[阅读原文](https://arxiv.org/abs/2610.41885)

## 内容

arXiv:2610.41885v1 Announce Type: cross
Abstract: Large language model (LLM)-based agents interact with external tools through protocols such as the Model Context Protocol (MCP), producing tool-call traces that may expose behavioral signals about users. In this work, we systematically study the risk of user-profile inference from MCP tool-call traces, where observers infer user attributes from protocol-valid tool interactions without access to user conversations. We introduce PrivacyTrace, a benchmark containing 1,000 synthetic user profiles and 4,000 agent trajectories across four domains, generated with real MCP tools from 25 servers. Experiments with four mainstream LLM attackers show that tool-call traces enable a 26.25% attack success rate for profile inference, compared with 17.97% from prior-based guessing. Further analysis reveals that tool arguments and returned results provide the main trace-grounded evidence, while linking traces across sessions further amplifies profiling risk. These findings demonstrate that MCP tool-call traces can act as effective behavioral side channels for user profiling, motivating the development of privacy-aware mechanisms for agent-tool interactions. Code and data are available at https://github.com/AI45Lab/PrivacyTrace.
