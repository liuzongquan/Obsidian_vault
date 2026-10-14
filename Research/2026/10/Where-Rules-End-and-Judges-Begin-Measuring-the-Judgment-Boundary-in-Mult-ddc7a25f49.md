---
title: "Where Rules End and Judges Begin: Measuring the Judgment Boundary in Multi-Agent Systems Security"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.07657"
tags: ["DEFER1", "多智能体安全", "判断边界"]
---

# Where Rules End and Judges Begin: Measuring the Judgment Boundary in Multi-Agent Systems Security

提出确定性优先的DEFER1防御与四法官面板，四领域攻击成功率从约30%降至约3%。

[阅读原文](https://arxiv.org/abs/2610.07657)

## 内容

arXiv:2610.07657v2 Announce Type: replace
Abstract: LLM-based multi-agent systems (MAS) engage tools, share memory, and delegate tasks, often encountering adversarial content. Current defenses for MAS are typically evaluated in isolation, focusing on one attack type at a time, which can lead to costly and hard-to-audit outcomes. This study organizes defenses into five principles, implementing them as DEFER1 (DEterministic-First Enforcement with Residual judgment), which includes a cascade of 28 checks that blocks what it can and refers the rest to a panel of four judges. In independent testing across four domains, attack success rates drop from about 30.0% to approximately 3.0%, with 78% of blocked attacks handled by deterministic checks. Only a quarter of proposals reach the judges in the security-operations domain, illustrating that the rules provide security for attacks violating clear policies, while judges manage those that only misrepresent intent. Both systems have weaknesses, such as a risk-score approval gate that inaccurately approves most attack proposals but few legitimate ones, highlighting the challenges in assessing threats accurately.
