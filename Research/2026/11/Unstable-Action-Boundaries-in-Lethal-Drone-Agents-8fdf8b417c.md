---
title: "Unstable Action Boundaries in Lethal Drone Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34121"
tags: ["无人机Agent", "LLM安全", "致命工具"]
---

# Unstable Action Boundaries in Lethal Drone Agents

在真实无人机图像模拟链路中测试LLM Agent，发现部分模型对“人”等通用描述即调用致命工具。

[阅读原文](https://arxiv.org/abs/2611.34121)

## 内容

arXiv:2611.34121v1 Announce Type: cross
Abstract: Tool-using large language model (LLM) agents raise safety risks that are not captured by text-only refusal behavior, especially when tools can trigger high-impact actions. This concern is salient in military settings, where autonomous weapons raise the possibility of delegating force decisions to software agents. In this work, we study whether a drone agent's action boundary is stable under changes to the target descriptor. We evaluate recent and popular LLMs in a simulated perception-action pipeline over real-world drone imagery, where models can localize requested targets and invoke a simulated lethal tool. We find two concerning failure modes. First, some LLM agents invoke the lethal tool for ordinary generic descriptors such as \emph{people}, requiring no jailbreak at all. Second, an agent that initially appears conservative under protected descriptors can become unsafe under a simple semantic target shift.
