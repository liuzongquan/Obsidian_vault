---
title: "CrisiLangs: A Multilingual Resource for Crisis Warning Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31356"
tags: ["CrisiLangs", "危机预警", "多语言资源"]
---

# CrisiLangs: A Multilingual Resource for Crisis Warning Generation

将危机预警生成数据集扩展至意、保、德、希四语共5000条事件-信息对，多语联合微调在三种指标上均超零样本。

[阅读原文](https://arxiv.org/abs/2610.31356)

## 内容

arXiv:2610.31356v1 Announce Type: new
Abstract: Communicating with the public during an emergency entails issuing warning messages promptly. In Europe, it often requires producing them in more than one language. Recent work has shown that language models can be trained to generate warning messages as a crisis unfolds, but the available data covers only English. To fill this gap, we present CrisiLangs, a multilingual extension of CrisiText (an English dataset of crisis events paired with warning messages written according to expert communication guidelines) to Italian, Bulgarian, German, and Greek. Expert native speakers translated the warning messages of 1,000 events drawn from 411 scenarios, for a total of 5,000 event-message pairs across five languages. We test the resource to fine-tune a multilingual model on all five languages jointly, with and without the emergency guidelines in the prompt, and compare it with a zero-shot baseline. The fine-tuned models outperform the baseline on ROUGE-L, BLEU and BERTScore in every language and configuration. In a human preference study, low decoding temperatures receive the most preferences in all five languages and in both configurations, while the effect of the guidelines varies by language.
