---
title: "Ignored, Not Refused: What Low Prompt-Injection Success Rates Hide in Small Tool-Using Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23254"
tags: ["间接提示注入", "工具Agent", "ATOM"]
---

# Ignored, Not Refused: What Low Prompt-Injection Success Rates Hide in Small Tool-Using Agents

论文审计3.3万条轨迹，发现低提示注入成功率多因Agent忽略而非拒绝。

[阅读原文](https://arxiv.org/abs/2610.23254)

## 内容

arXiv:2610.23254v1 Announce Type: new
Abstract: Tool-using agents read untrusted external content, which exposes them to indirect prompt injection (IPI), where hidden instructions hijack the agent's tool calls. Benchmarks measure IPI security by the attack success rate (ASR), which treats every failed attack as a successful defense. To test this assumption, we audit 33,000 trajectories from eleven open-weight agents (2-14B parameters) on InjecAgent and AgentDojo. A label-blind LLM judge shows that most failed attacks are ignored (76-80%) rather than refused (17-18%). With identical model weights, changing only the system prompt shifts InjecAgent ASR from 0.2% to 43%. Our Attack-Task Outcome Matrix (ATOM) further shows that in 21.7% of AgentDojo episodes, the agent stayed safe but did not complete the user's task. A low ASR therefore mostly reflects agents silently ignoring injections, not refusing them. Evaluations should report how attacks fail and whether the user's task is completed, alongside ASR. We release the labeled corpus, judge prompt, and analysis code.
