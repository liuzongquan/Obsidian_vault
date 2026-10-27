---
title: "Did the Model Use That? Counterfactual Training Boosts Self-Attribution in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35295"
tags: ["CREDIT", "自我归因", "反事实训练"]
---

# Did the Model Use That? Counterfactual Training Boosts Self-Attribution in Language Models

指出11个前沿模型很少标注影响其答案的信息，提出用反事实标签直接监督最终答案自我归因的CREDIT，在四个开源模型上显著改善。

[阅读原文](https://arxiv.org/abs/2610.35295)

## 内容

arXiv:2610.35295v1 Announce Type: new
Abstract: A fundamental challenge for explainable and accountable language models is revealing how external information influences their answers. This paper examines whether models are self-attributive: that is, whether they indicate when -- and only when -- their responses to questions are influenced by information provided alongside the question. Furthermore, we explore how self-attribution can be improved through counterfactual training, which explicitly teaches models to distinguish between answers that do and do not depend on supplied information.
We found that most of the eleven frontier models rarely attribute influential information in their answers, and the rest attribute non-influential information. Training acknowledgment into reasoning does not fix this: the acknowledgment does not reach the final answer.
We introduce CREDIT, which directly supervises final-answer self-attribution with counterfactual labels, without the need for human annotation. CREDIT substantially improves attribution in four open models, including two distilled reasoning models, and outperforms reasoning-level fine-tuning and prompting baselines. Among answers that agree with a user's suggestion, CREDIT distinguishes those changed by the suggestion from those the model would have given anyway. Gains transfer partly to unseen information types and prompts containing sources that support conflicting answers.
