---
title: "Language models represent more about emphasis than they can tell you"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25808"
tags: ["韵律重音", "线性探针", "语音模型"]
---

# Language models represent more about emphasis than they can tell you

实验显示文本模型判断重音最高68.8%、提示难超基线，而语音模型达84.7%。

[阅读原文](https://arxiv.org/abs/2611.25808)

## 内容

arXiv:2611.25808v1 Announce Type: new
Abstract: Prosodic prominence can largely be predicted from the words of a sentence, but part of it depends on how the speaker reads it. We study how much of prominence language models recover from text, whether they can report it when asked, and what the speech signal adds. On read English speech labelled for word-level prominence, we compare frozen and fine-tuned text models, prompted large language models (LLMs) and speech models on the same words. All text models end within about one point of each other, at best 68.8% on the 3-way task, and largely make the same errors. With the prompts we tested, LLMs do no better than a word-majority baseline, even with 500 examples. Linear probes find more in their representations. Speech models reach 84.7%. We argue that text determines only part of prominence, and that the rest has to be heard. LLMs encode what the text determines, but prompting does not bring it out: they represent more about where the emphasis falls than they tell you.
