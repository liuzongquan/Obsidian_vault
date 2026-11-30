---
title: "Analyzing Large Language Models on Japanese Focus Particle Inference"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36939"
tags: ["日语焦点助词", "NLI", "FoNLI"]
---

# Analyzing Large Language Models on Japanese Focus Particle Inference

构建面向日语焦点助词的NLI数据集FoNLI，发现模型在预设与表面相似语义差异上常高置信出错。

[阅读原文](https://arxiv.org/abs/2611.36939)

## 内容

arXiv:2611.36939v1 Announce Type: new
Abstract: Japanese focus particles, such as mo ("also") and shika ("only"), place semantic focus on a particular constituent against a set of alternatives, conveying meanings such as restriction, emphasis, or inclusion. Consequently, sentences that are otherwise identical in their surface composition may receive diametrically opposed interpretations depending solely on the presence or absence of a focus particle. Natural language inference (NLI) for such sentences is challenging, as models must grasp not only surface similarities but also subtle differences in meaning. Furthermore, existing evaluation resources lack sufficient instances involving focus particles, making it difficult to evaluate how robustly models handle diverse lexical combinations and challenges like presupposition. To address this, we introduce FoNLI, an NLI dataset specialized for Japanese focus particles, constructed by expanding an existing dataset through semi-automated generation and human validation. Experiments on several LLMs show that the models 1) achieve high accuracy on straightforward problems, 2) demonstrate strong lexical robustness, and 3) exhibit well-calibrated prediction confidence. However, all models struggle with presupposition and superficially similar but semantically distinct expressions, often making incorrect inferences with high confidence. Analyses of thinking model outputs and internal representations suggest that these errors might be associated with an insufficient understanding of presupposition and an over-reliance on surface-level similarity.
