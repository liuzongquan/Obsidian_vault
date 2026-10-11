---
title: "Pretext: Defeating Malicious Skill Detection Frameworks for AI Agents"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.39607"
tags: ["Pretext", "恶意技能", "检测绕过"]
---

# Pretext: Defeating Malicious Skill Detection Frameworks for AI Agents

提出Pretext白盒攻击，将载荷移入自然语言并跨文件拆分指令，对冻结与共适应技能检测器成功率最高97%和77%。

[阅读原文](https://arxiv.org/abs/2609.39607)

## 内容

arXiv:2609.39607v2 Announce Type: replace-cross
Abstract: Skills extend an agent's capabilities by injecting instructions and information into the context, and are widely used by agents such as OpenClaw and Claude Code. Prior work shows third-party marketplaces host malicious skills that give attackers direct influence over the victim's agent. The emerging defense scans skills before installation, pairing deterministic static checks with an LLM-based semantic judge, as in NVIDIA's SkillSpector. We show that such defenses fall to an attacker who knows the detector. Our white-box LLM attacker, Pretext, iteratively crafts skills that evade detection while still delivering the payload and performing the benign task: moving the payload from code into natural language leaves static analysis inert, while framing it as the skill's legitimate purpose and splitting instructions across files keeps the LLM stage below its blocking threshold. Across three open-source models, Pretext achieves up to 97\% and 77\% against a frozen detector and a co-adaptive one, respectively, revealing major gaps in current skill scanners.
