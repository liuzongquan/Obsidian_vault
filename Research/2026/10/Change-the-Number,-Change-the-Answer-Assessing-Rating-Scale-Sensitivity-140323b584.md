---
title: "Change the Number, Change the Answer: Assessing Rating Scale Sensitivity in LLM-Based Text Scoring"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22187"
tags: ["量表敏感性", "LLM文本打分", "构念测量"]
---

# Change the Number, Change the Answer: Assessing Rating Scale Sensitivity in LLM-Based Text Scoring

系统测试量表格式、点数与符号对LLM打分的影响，改变单一设计平均使归一化分数偏移约0.10、约20%文本换类。

[阅读原文](https://arxiv.org/abs/2610.22187)

## 内容

arXiv:2610.22187v1 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly used in computational social science to assign scalar scores to social and psychological constructs. However, studies use different rating scales, and whether their scores remain comparable across scale designs is understudied. To address this gap, we define and systematically investigate scale sensitivity, the variation in LLM-generated scores caused by rating scale design. We distinguish numerical sensitivity, changes in normalized scores, from semantic sensitivity, changes in score interpretation. To assess both, our experimental design crosses 2 formats (continuous vs. ordinal), 4 ranges (3, 5, 11, and 21 points), and 2 signs (signed vs. unsigned) across 3 tasks (political leaning, sentiment, and toxicity), 2 prompting strategies (zero-shot and rubric-based), and 5 LLMs. We find that changing one design element shifts normalized scores by about 0.10 on average and changes the category of roughly 20% of texts. Sensitivity is greatest for toxicity, the only unipolar construct examined. Also, rubric-based prompting does not reduce sensitivity compared with zero-shot prompting. We provide practical guidance for designing more reliable LLM-based text scoring and highlight the need for robustness checks across alternative scales.
