---
title: "When Rubrics Fail: Hallucinations Reveal Blind Spots in Medical AI Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.12718"
tags: ["评分量表", "医疗幻觉", "HealthBench"]
---

# When Rubrics Fail: Hallucinations Reveal Blind Spots in Medical AI Evaluation

通过对照误差注入实验发现评分量表常漏检临床相关幻觉，建议补充检索式事实校验。

[阅读原文](https://arxiv.org/abs/2609.12718)

## 内容

arXiv:2609.12718v2 Announce Type: replace
Abstract: Hallucinations can undermine clinician trust in LLMs, making it important that evaluation methods capture clinically relevant errors. Rubric-based evaluation has become the leading approach for assessing LLMs in medicine, but it is unclear whether rubric scores reflect such errors. We first study this in a controlled setting using MedHallu, finding that more specific rubrics better distinguish correct from hallucinated responses. To test this systematically, we develop a taxonomy of medical hallucination types and a clinician-validated error-injection pipeline that creates matched correct and error-injected responses. Across HealthBench, HealthBench Professional, and LiveMedBench, our clinically relevant hallucinations are missed by rubrics, often leaving scores unchanged. We find that rubrics are most effective when explicitly checking facts, and are less effective for additional or unexpected errors they do not anticipate. A preliminary retrieval-based factuality check recovers some of the rubric-blind errors, suggesting a complementary approach. These findings reveal systematic blind spots in current medical evaluation of LLMs and suggest that rubric scores alone are insufficient to establish clinical reliability, potentially undermining clinician trust and confidence in clinical deployment.
