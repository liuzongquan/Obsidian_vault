---
title: "Where Are Language-Specific Features Represented in Multilingual LLMs? Everywhere"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25505"
tags: ["多语言LLM", "语言特征表示", "Llama 3.2"]
---

# Where Are Language-Specific Features Represented in Multilingual LLMs? Everywhere

通过葡西细粒度分析和200+语言识别实验，挑战语言特征仅集中于首尾层的观点，发现全层可恢复语言身份。

[阅读原文](https://arxiv.org/abs/2610.25505)

## 内容

arXiv:2610.25505v1 Announce Type: new
Abstract: Previous work has argued that multilingual LLMs encode language-specific features most strongly in their initial and final layers, implying that intermediate layers support language-agnostic representations. This paper reconsiders this finding by performing four different experiments: three that undertake a fine-grained analysis of representations of Portuguese and Spanish, two closely related languages, and one large-scale language identification experiment that covers over 200 languages. The results of these experiments challenge the strict separation between language-specific and language-agnostic layers in multilingual LLMs, using Llama 3.2 1B as a test case. By analyzing and manipulating contextual sentence embeddings, we demonstrate that language identity remains strongly recoverable throughout the model rather than being restricted to initial and final layers. Moreover, we find that the model tends to classify ambiguous strings as closer to Spanish than to Portuguese, revealing a skew in model behavior that differs from human judgments.
