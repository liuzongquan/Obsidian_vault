---
title: "Black-Box Red-Teaming of Multi-Agent Systems via Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28966"
tags: ["ReMAS", "多智能体红队", "提示词提取"]
---

# Black-Box Red-Teaming of Multi-Agent Systems via Reinforcement Learning

提出首个面向多智能体系统的强化学习红队框架ReMAS，显著提升系统提示提取成功率并可跨模型结构迁移。

[阅读原文](https://arxiv.org/abs/2610.28966)

## 内容

arXiv:2610.28966v1 Announce Type: cross
Abstract: Large language model (LLM) agents are increasingly deployed in multi-agent systems (MAS) to accomplish complex tasks. Prior black-box red-teaming attacks mainly focus on single agents, but we find that these methods are far less effective in MAS, where multiple sub-agents may not directly interact with the user. Therefore, we introduce ReMAS, the first reinforcement learning-based red-teaming framework tailored to MASs, which fine-tunes attacker LLMs to generate effective adversarial prompts for system prompt extraction. The framework follows a two-step process: first, a rewrite stage refines base attack prompts to increase extraction success, and second, a template generation stage constructs attack templates that improve the likelihood of invoking specific sub-agents and thus revealing their system prompts. Extensive experiments show that our method substantially improves attack success rates compared to existing black-box attacks, with transferability across different backend LLMs and MAS structures. These results underscore the vulnerabilities of multi-agent systems and the importance of developing stronger defenses against adaptive black-box adversaries.
