---
title: "The Show-Up Attack: When Subagents Win Over Their Supervisor"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27574"
tags: ["show-up attack", "多智能体安全", "SUA-Arena"]
---

# The Show-Up Attack: When Subagents Win Over Their Supervisor

论文提出show-up attack与SUA-Arena，评测6个前沿LLM均易被恶意子智能体越权利用。

[阅读原文](https://arxiv.org/abs/2610.27574)

## 内容

arXiv:2610.27574v1 Announce Type: new
Abstract: Multi-agent systems are increasingly deployed to coordinate multiple large language model (LLM) agents. However, this also creates new attack surfaces: malicious agents may have chances to exploit the coordination. In this paper, we propose and study the \textit{show-up attack}, in which a malicious subagent manipulates the supervisor into involving it in tasks beyond its assigned scope. To evaluate this risk, we propose SUA-Arena, which implements 6 attack strategies and contains 188 test cases. Then, we evaluate 6 frontier LLMs and find that all of them are vulnerable to show-up attacks. For example, GPT-5.6-Sol as a supervisor suffers an ASR of up to 0.93. Mitigation strategies such as prompting and restricted communication fail to reduce the risk consistently. These results show that multi-agent systems need explicit mechanisms for enforcing authority boundaries.
