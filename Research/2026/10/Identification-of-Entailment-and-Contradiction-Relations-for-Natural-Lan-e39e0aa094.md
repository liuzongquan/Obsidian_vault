---
title: "Identification of Entailment and Contradiction Relations for Natural Language Argumentation: A Neurosymbolic Approach"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2405.01259"
tags: ["AMR图", "文本蕴含", "SAT求解"]
---

# Identification of Entailment and Contradiction Relations for Natural Language Argumentation: A Neurosymbolic Approach

提出神经符号方法，将文本转为AMR图再译为命题逻辑并用SAT求解，配合松弛方法在三个RTE数据集上表现良好且可解释。

[阅读原文](https://arxiv.org/abs/2405.01259)

## 内容

arXiv:2405.01259v2 Announce Type: replace
Abstract: Argumentation is an important cognitive activity that involves the scrutiny of arguments and counterarguments. When given an argument, it is desirable that its premises entail its claim, and that the premises and claim are consistent, and when given a pair of arguments, it is desirable to check whether one argument supports or attacks another. If the arguments are in natural language, then we could use methods for natural language inference, also known as recognizing textual entailment (RTE). The state-of-the-art RTE methods use machine learning and deep learning, but these are not explainable. An alternative approach which we investigate in this paper is to translate text into an abstract meaning representation (AMR) graph. For this we use a pre-trained AMR parser. We then translate the AMR graph into propositional logic and use a SAT solver for automated reasoning. In text, often common sense suggests that an entailment (or contradiction) relationship holds between a premise and a claim, but because different wordings are used, this is not identified from their logical representations. To address this, we introduce relaxation methods to allow replacement or forgetting of some propositions. Our experimental results show our approach performs well on three RTE datasets. The benefit of our approach is that we have a logical representation of premises and claims, and of the relaxations that are used to identify the entailment and contradiction relations.
