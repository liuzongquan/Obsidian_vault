---
title: "Say Shibboleth: Fingerprinting the LLMs and Harnesses Behind Agentic Attacks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12386"
tags: ["shibboleth陷阱", "Agent指纹", "蜜罐"]
---

# Say Shibboleth: Fingerprinting the LLMs and Harnesses Behind Agentic Attacks

用蜜罐式shibboleth陷阱从遥测推断攻击方LLM与harness，15个候选模型top-1约90%。

[阅读原文](https://arxiv.org/abs/2611.12386)

## 内容

arXiv:2611.12386v2 Announce Type: replace-cross
Abstract: We study the fingerprinting of agentic cyberattacks. Our objective is to reliably infer information about the attacker's configuration, such as LLM version and harness, from telemetry. To achieve this, we introduce a technique we call shibboleth traps: modular honeypot services designed to elicit discriminative behaviors from agentic attackers. The traps make informative interactions a condition for obtaining resources the agent seeks, eliciting model declarations and characteristic writing without requiring a successful prompt injection.
To achieve harness fingerprinting, we introduce general mechanisms to indirectly probe peculiar execution behaviors of harnesses. These probes reveal how a harness masks secrets in tool output, enforces command time limits, and schedules tool calls, using only the effects visible in subsequent requests.
We show that combined declarative and behavioral inference distinguishes among 15 candidate models with an average 90% top-1 accuracy, with behavioral classifiers evaluated on held-out harnesses or task families. In a separate experiment across four harnesses, fixed probe rules identify the correct harness with 92% accuracy. When instructed to conceal their identity, agents still leave useful behavioral evidence even as their declarations become uninformative.
