---
title: "Language models represent more about emphasis than they can tell you"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25808"
tags: ["重音预测", "线性探针", "语音模型"]
---

# Language models represent more about emphasis than they can tell you

发现语言模型编码的重音信息多于提示可报告内容，语音模型最佳准确率84.7%。

[阅读原文](https://arxiv.org/abs/2611.25808)

## 内容

arXiv:2611.25808v2 Announce Type: replace
Abstract: Prosodic prominence can largely be predicted from text, but part of it depends on how the speaker reads the sentence. We examine how much information about emphasis language models recover from text, whether they can report it when asked, and what the speech signal adds. Using English speech data with automatically derived word-level emphasis labels, we compare frozen and fine-tuned text models, prompted large language models (LLMs) and speech models on the same words. The text models end within about one point of each other, at best 68.8% on the 3-way task, and make many of the same errors. With the prompts we tested, the LLMs do no better than a word-majority baseline, even with 500 examples. While LLM responses contain some contextual information, they contain less than linear probes find in the model representations, and the gap does not close when the answers are recalibrated or the question is asked differently. The best speech model reaches 84.7%. We argue that text determines only part of the emphasis, and that the rest has to be heard. LLMs encode what the text determines, but prompting reveals only part of it: LLMs represent more about where the emphasis falls than they tell us.
