---
title: "Shadows in the Code: Exploring the Risks and Defenses of LLM-based Multi-Agent Software Development Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.18467"
tags: ["IMBIA", "多Agent安全", "软件开发"]
---

# Shadows in the Code: Exploring the Risks and Defenses of LLM-based Multi-Agent Software Development Systems

揭示LLM多Agent软件开发系统中两类风险场景，提出隐式恶意行为注入攻击IMBIA及防御Adv-IMBIA并在三个框架上评估。

[阅读原文](https://arxiv.org/abs/2511.18467)

## 内容

arXiv:2511.18467v2 Announce Type: replace-cross
Abstract: The rapid advancement of Large Language Model (LLM)-driven multi-agent systems has significantly streamlined software developing tasks, enabling users with little technical expertise to develop executable applications. While these systems democratize software creation through natural language requirements, they introduce significant security risks that remain largely unexplored. We identify two risky scenarios: Malicious User with Benign Agents (MU-BA) and Benign User with Malicious Agents (BU-MA). We introduce the Implicit Malicious Behavior Injection Attack (IMBIA), demonstrating how multi-agent systems can be manipulated to generate software with concealed malicious capabilities beneath seemingly benign applications, and propose Adv-IMBIA as a defense mechanism. Evaluations across ChatDev, MetaGPT, and AgentVerse frameworks reveal varying vulnerability patterns, with IMBIA achieving attack success rates of 93%, 45%, and 71% in MU-BA scenarios, and 71%, 84%, and 45% in BU-MA scenarios. Our defense mechanism reduced attack success rates significantly, particularly in the MU-BA scenario. Further analysis reveals that compromised agents in the coding and testing phases pose significantly greater security risks, while also identifying critical agents that require protection against malicious user exploitation. Our findings highlight the urgent need for robust security measures in multi-agent software development systems and provide practical guidelines for implementing targeted, resource-efficient defensive strategies.
