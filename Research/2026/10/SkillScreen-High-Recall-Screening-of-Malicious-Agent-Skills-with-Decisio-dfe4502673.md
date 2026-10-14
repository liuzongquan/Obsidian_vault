---
title: "SkillScreen: High-Recall Screening of Malicious Agent Skills with Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17727"
tags: ["SkillScreen", "恶意技能", "智能体安全"]
---

# SkillScreen: High-Recall Screening of Malicious Agent Skills with Decision Models

SkillScreen单次前向评分SKILL.md恶意性，在未见攻击族上达99%召回并降低误报。

[阅读原文](https://arxiv.org/abs/2610.17727)

## 内容

arXiv:2610.17727v1 Announce Type: cross
Abstract: Agent skills turn natural-language instructions into actions, creating a security challenge: legitimate automation and malicious behaviour can look deceptively similar. A practical screen must catch nearly every attack while keeping the review load manageable. We present SkillScreen, a compact decision model trained to score skill maliciousness directly from SKILL.md in a single forward pass. On MaliciousSkillBench, SkillScreen flags 20-25% of benign skills at 99% recall on unseen attack families, substantially fewer than the word-level classifier and prompted LLM judges tested. Under the same training protocol, it also generalizes better than a fully fine-tuned encoder to unseen sources. Yet unfamiliar benign sources sharply increase false positives, showing that recognizing new attacks does not ensure reliable screening of new skill collections. Our results demonstrate the value of task-trained decision models for high-recall skill screening. Project page: https://jerroldh.github.io/SkillScreen-webpage/
