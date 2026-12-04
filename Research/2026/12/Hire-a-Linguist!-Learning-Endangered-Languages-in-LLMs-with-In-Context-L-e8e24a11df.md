---
title: "Hire a Linguist!: Learning Endangered Languages in LLMs with In-Context Linguistic Descriptions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2402.18025"
tags: ["LINGOLLM", "濒危语言", "上下文学习"]
---

# Hire a Linguist!: Learning Endangered Languages in LLMs with In-Context Linguistic Descriptions

提出免训练LINGOLLM，用词典语法书等提示让LLM处理濒危语言，10个方向BLEU从0升至10.5。

[阅读原文](https://arxiv.org/abs/2402.18025)

## 内容

arXiv:2402.18025v3 Announce Type: replace
Abstract: How can large language models (LLMs) process and translate endangered languages? Many languages lack a large corpus to train a decent LLM; therefore existing LLMs rarely perform well in unseen, endangered languages. On the contrary, we observe that 2000 endangered languages, though without a large corpus, have a grammar book or a dictionary. We propose LINGOLLM, a training-free approach to enable an LLM to process unseen languages that hardly occur in its pre-training. Our key insight is to demonstrate linguistic knowledge of an unseen language in an LLM's prompt, including a dictionary, a grammar book, and morphologically analyzed input text. We implement LINGOLLM on top of two models, GPT-4 and Mixtral, and evaluate their performance on 5 tasks across 8 endangered or low-resource languages. Our results show that LINGOLLM elevates translation capability from GPT-4's 0 to 10.5 BLEU for 10 language directions. Our findings demonstrate the tremendous value of linguistic knowledge in the age of LLMs for endangered languages. Our data, code, and model generations can be found at https://github.com/LLiLab/llm4endangeredlang.
