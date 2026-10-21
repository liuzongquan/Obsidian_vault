---
title: "When Retrieval Partially Conflicts with Skills: Understanding Procedural Hallucination in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25827"
tags: ["程序性幻觉", "SourceClash", "技能冲突"]
---

# When Retrieval Partially Conflicts with Skills: Understanding Procedural Hallucination in Language Models

提出SourceClash基准，发现冲突检索下模型有效答案率从78.2%降至25.7%。

[阅读原文](https://arxiv.org/abs/2610.25827)

## 内容

arXiv:2610.25827v1 Announce Type: cross
Abstract: Language models increasingly use skills that provide reusable instructions and procedures for task execution. After a relevant skill has been selected, the model may need to apply its governing procedure together with retrieved task context. When the retrieved context is useful but contains cues that violate the skill, the model must retain compatible information while rejecting the conflicting cues. We study failures in which the model adopts such cues and produces a retrieval-supported but skill-invalid answer, which we call procedural hallucination. We introduce SourceClash, a matched benchmark with 1,271 bundles and 6,355 prompts across ten procedural domains. Each bundle fixes the task, skill specification, and answer space while varying the relation between the skill and retrieval. Across nine models, valid-answer rates average 25.7% under conflicting retrieval, compared with 78.2% and 72.8% under two supportive retrieval settings. Mechanistic analysis of open-weight models shows that the answer-preference difference typically reaches its maximum shortly after generation begins. Residual replacement moves the model toward valid answers, while attention decomposition attributes most of the repair to value vectors. Intervention at the identified value pathway also improves final answer validity. These results characterize how partly conflicting retrieval changes skill-guided generation.
