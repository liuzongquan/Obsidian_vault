---
title: "Hidden Commitment: When Language Models Silently Pick a Side and How Steering Can Surface It"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38296"
tags: ["隐性承诺", "激活操纵", "冲突问答"]
---

# Hidden Commitment: When Language Models Silently Pick a Side and How Steering Can Surface It

发现语言模型在文档冲突时可隐式偏向某一来源，识别出残差来源选择方向，并可通过改变该方向来改变其选择。

[阅读原文](https://arxiv.org/abs/2610.38296)

## 内容

arXiv:2610.38296v1 Announce Type: new
Abstract: Language-model answers are often treated as a visible record of the internal decision that produced them. We test this assumption in conflicting-context question answering, where two supplied documents support incompatible answers. A model can process the disagreement and still return a one-sided answer, even under prompts that ask it to disclose conflict. In Qwen 0.8B, hidden source commitment is captured by a residual source-choice direction whose sign tracks which document the answer uses. Sparse middle-layer MLP writers feed the same coordinate, and steering the coordinate changes the chosen source. A transfer run on Gemma 3 1B preserves the source-choice readout and sparse-write bridge under LLM-audited labels. Conflict disclosure follows a different pattern, appearing weaker, later-layer, and only partially steerable. These results support a practical monitoring strategy for retrieval systems that detects silent source commitment with residual readouts and pairs conflict-surfacing prompts with disclosure steering when the model has selected a side under disagreement.
