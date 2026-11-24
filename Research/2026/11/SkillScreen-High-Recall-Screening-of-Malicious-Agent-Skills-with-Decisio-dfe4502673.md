---
title: "SkillScreen: High-Recall Screening of Malicious Agent Skills with Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.17727"
tags: ["SkillScreen", "恶意技能筛查", "高召回"]
---

# SkillScreen: High-Recall Screening of Malicious Agent Skills with Decision Models

提出单次前向的决策模型筛查恶意Agent技能，99%召回下仅误报20-25%良性技能。

[阅读原文](https://arxiv.org/abs/2610.17727)

## 内容

arXiv:2610.17727v4 Announce Type: replace-cross
Abstract: Agent skills turn natural-language instructions into actions, creating a security challenge: legitimate automation and malicious behaviour can look deceptively similar. A practical screen must catch nearly every attack while keeping the review load manageable. We present SkillScreen, a compact decision model trained to score skill maliciousness directly from SKILL$.$md in a single forward pass. On MaliciousSkillBench, SkillScreen flags 20-25% of benign skills at 99% recall on unseen attack families, substantially fewer than the word-level classifier and prompted LLM judges tested. Under the same training protocol, it also generalizes better than a fully fine-tuned encoder to unseen sources. Yet unfamiliar benign sources sharply increase false positives, showing that recognizing new attacks does not ensure reliable screening of new skill collections. Our results demonstrate the value of task-trained decision models for high-recall skill screening. Project page: https://jerroldh.github.io/SkillScreen-webpage/
