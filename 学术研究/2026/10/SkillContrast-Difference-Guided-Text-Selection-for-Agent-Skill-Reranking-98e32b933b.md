---
title: "SkillContrast: Difference-Guided Text Selection for Agent Skill Reranking"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 74
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11650"
tags: ["SkillContrast", "技能重排", "差异文本选择"]
---

# SkillContrast: Difference-Guided Text Selection for Agent Skill Reranking

提出免训练选择器SkillContrast，保留检索技能间的差异文本，比TF-IDF多54-72个干净命中且省51.1-58.8% token。

[阅读原文](https://arxiv.org/abs/2610.11650)

## 内容

arXiv:2610.11650v1 Announce Type: cross
Abstract: Similar agent skills can share instructions but differ in their conditions of use. Query-based text selection may retain shared instructions and omit these distinctions. We introduce SkillContrast, a training-free selector that compares retrieved skills and retains their differing text with local context for a pretrained reranker. On 1,235 requests from SameCapRisk-Bench, it yields 54-72 more clean hits (requests that retrieve a helpful skill without its marked risky sibling) than TF-IDF query selection at identical per-candidate input lengths, across 2 retrievers and 2 reranker sizes. Length-matched component replacements identify differing text as the main contributor in the primary setting, with smaller, mixed context effects. Relative to full skill bodies, SkillContrast uses 51.1-58.8% fewer model-input tokens, with 10-18 fewer clean hits at 0.6B and matching or higher observed clean-hit counts at 4B. Candidate-relative differences thus complement query relevance in selecting compact reranking inputs.
