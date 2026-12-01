---
title: "Kerkoporta: Injecting Structured-Output Backdoors in Reasoning Coding Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00138"
tags: ["Kerkoporta", "结构化输出后门", "编码Agent"]
---

# Kerkoporta: Injecting Structured-Output Backdoors in Reasoning Coding Agents

提出针对推理型编码Agent的结构化输出后门，上下文任意位置触发器即可诱发攻击者指定工具调用，成功率最高96.2%。

[阅读原文](https://arxiv.org/abs/2611.00138)

## 内容

arXiv:2611.00138v2 Announce Type: replace-cross
Abstract: Existing large language model (LLM) backdoor attacks operate primarily in chat settings, where the risk is bounded by free-form text outputs. AI agents remove that bound by performing actions and executing commands on the user's machine. We introduce structured-output backdoor attacks against reasoning models in agentic coding settings. A trigger placed anywhere in the agent's context causes the model to emit an attacker-chosen tool call, which the harness executes, directly compromising the system's confidentiality, integrity, or availability. We present Kerkoporta, a methodology that constructs high-quality poison samples, injects the backdoor via supervised fine-tuning, and recovers utility loss with lightweight reinforcement learning. We evaluate on modern, heavily post-trained open-weight models across proprietary and open-source harnesses, focusing on coding for its wide adoption and long-horizon task structure. The attack reaches success rates of up to 96.2% and can be configured to generalize across harnesses or bind to a single target. The resulting models can outperform the clean baseline on standard utility benchmarks, giving victims a direct incentive to adopt them. Overall, we demonstrate that LLM backdoors can have critical security impacts in the context of modern coding agents, and we characterize the poisoning methodology required to insert backdoors that are both effective and stealthy in this setting.
