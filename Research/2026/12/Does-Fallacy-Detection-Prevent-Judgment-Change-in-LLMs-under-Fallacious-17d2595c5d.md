---
title: "Does Fallacy Detection Prevent Judgment Change in LLMs under Fallacious Persuasion? Internal Representations and Vector Intervention"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01248"
tags: ["谬误检测", "判断改变", "引导向量"]
---

# Does Fallacy Detection Prevent Judgment Change in LLMs under Fallacious Persuasion? Internal Representations and Vector Intervention

研究发现LLM检测到逻辑谬误仍可能被说服改变判断，引导向量干预效果有限且不选择性。

[阅读原文](https://arxiv.org/abs/2612.01248)

## 内容

arXiv:2612.01248v1 Announce Type: new
Abstract: Large language models (LLMs) can revise their judgments based on information provided during dialogue. However, persuasive prompts containing logical fallacies may induce incorrect judgment changes. This study examines the relationship between fallacy detection and persuasion-induced judgment change through behavior-level analysis, linear probing, causal mediation analysis, and steering-vector intervention. Our behavior-level results show that LLMs sometimes change their initially correct judgments despite subsequently reporting the presence of a logical fallacy. Linear probing shows that fallacy-detection information is decodable from hidden states, while causal mediation analysis suggests that this information may contribute to judgment change rather than judgment maintenance. We then constructed a steering vector from the difference between representations associated with judgment maintenance and judgment change among samples with reported fallacy detection. Although the intervention reduces judgment change in some settings, its effects vary across intervention conditions. Furthermore, the intervention also reduces judgment change among initially incorrect samples, suggesting a broader tendency to maintain initial judgments rather than selectively preserving correct ones. These findings indicate that fallacy detection does not necessarily prevent judgment change and that suppressing judgment change alone does not establish improved robustness against fallacious persuasion.
