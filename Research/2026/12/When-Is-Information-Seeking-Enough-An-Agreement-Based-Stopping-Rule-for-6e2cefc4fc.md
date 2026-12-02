---
title: "When Is Information Seeking Enough? An Agreement-Based Stopping Rule for Text-Only Agentic LLMs on Visual Questions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01097"
tags: ["Agree-or-Ask", "智能体框架", "视觉问答"]
---

# When Is Information Seeking Enough? An Agreement-Based Stopping Rule for Text-Only Agentic LLMs on Visual Questions

提出免训练框架Agree-or-Ask，用两次描述下答案一致性决定纯文本LLM是否继续向VLM提问，17项对比平均提升4.4分。

[阅读原文](https://arxiv.org/abs/2612.01097)

## 内容

arXiv:2612.01097v1 Announce Type: new
Abstract: Decoupled frameworks let a text-only reasoning large language model (LLM) acquire visual evidence from a vision-language model (VLM) and, in multi-round agentic frameworks, decide at each round whether to query the VLM again or to answer. Most such frameworks base this decision on the LLM's self-assessment, although the LLM cannot inspect the image to verify the VLM's outputs or identify what they omit. We propose Agree-or-Ask (AoA), a training-free framework that adds an agreement check to this self-assessment and conditions two samples of the LLM on different question-agnostic descriptions of the image: the loop stops once the two samples agree on the answer, and otherwise turns their requests or disagreement into questions for the VLM. In the same loop, two samples that stop on agreement are 1.6 to 2.0 points more accurate than a single sample with a self-judged stop, and a second description adds 0.7 to 1.0 points. With different descriptions, a first-round agreement is also more often correct than with a shared or concatenated description. AoA exceeds the published results of decoupled frameworks in all 17 comparisons across 4 VLM-LLM pairs and 5 benchmarks, by 4.4 points on average. Our results suggest that text-only LLMs could answer visual questions more accurately than prior decoupled frameworks have shown. Code is available at https://github.com/HanlingJ/agree-or-ask.
