---
title: "Investigating the Impact of Learner Errors on Social Bias in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29896"
tags: ["语法错误", "社会偏见", "非母语"]
---

# Investigating the Impact of Learner Errors on Social Bias in Large Language Models

论文用受控框架注入学习者语法错误，发现错误率越高 LLM 社会偏见越强，介词错误影响最大。

[阅读原文](https://arxiv.org/abs/2610.29896)

## 内容

arXiv:2610.29896v2 Announce Type: replace
Abstract: Existing social bias benchmarks evaluate large language models mostly on fluent, well-formed English, reflecting native speaker usage and leaving non-native writers unrepresented. To address this gap, we investigate how grammatical errors by non-native writers affect social bias. We develop a controlled framework that injects common learner errors into prompts and apply it to three bias benchmarks covering stereotype alignment and demographic preference across gender, race, and religion. We find that grammatical errors increase bias, and the effect grows with the error rate. Among the four common error types we consider, preposition errors produce the largest and most consistent increase in stereotype alignment. Our analysis suggests that errors increase bias when they are more likely to interfere with comprehension. Finally, fine-tuning on erroneous texts reduces the bias increase caused by grammatical errors. Our findings show that bias evaluations based exclusively on well-formed prompts may underestimate the bias experienced by users whose English contains grammatical errors.
