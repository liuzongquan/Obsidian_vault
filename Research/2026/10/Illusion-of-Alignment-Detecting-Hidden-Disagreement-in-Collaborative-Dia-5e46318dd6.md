---
title: "Illusion of Alignment: Detecting Hidden Disagreement in Collaborative Dialogue"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.08210"
tags: ["对齐幻觉", "IoA-Suite", "IoA-Prober-8B"]
---

# Illusion of Alignment: Detecting Hidden Disagreement in Collaborative Dialogue

提出IoA-Suite检测协作对话中的隐藏分歧，最佳模型F1仅49.5%，IoA-Prober-8B在18场真实会议中平均发现2.89个未言明分歧。

[阅读原文](https://arxiv.org/abs/2608.08210)

## 内容

arXiv:2608.08210v2 Announce Type: replace
Abstract: Collaborative dialogue can end with apparent agreement while participants still differ on goals, assumptions, or execution plans, creating an \textbf{illusion of alignment (IoA)}. A real-user study across 18 meetings confirms that IoA arises routinely in human collaboration. Yet IoA poses a paradox: if participants were aware of such disagreements, they would already be explicit; if not, they cannot articulate them when asked, leaving IoA invisible to both participants and observers. In this work, we make IoA detectable by generating diagnostic multiple-choice questions whose divergent answers across participants provide direct behavioral evidence of hidden disagreement. We construct \textbf{IoA-Suite}, a dataset and evaluation protocol for detecting hidden disagreement, spanning five task types and six domains. We find that even the best model attains only 49.5\% F1, with the bottleneck traced to private context that the dialogue does not surface. We then train \textbf{IoA-Prober-8B} based on IoA-Suite, reaching 51.8\% F1 on IoA-Suite. Across the aforementioned 18 real meetings, it surfaces 2.89 hidden disagreements per meeting that participants confirm they had not voiced, transferring to live human dialogue. Further, in multi-agent collaboration, pairing IoA-Prober-8B with LLM agents improves downstream task performance on BigCodeBench-Hard and HiddenBench.
