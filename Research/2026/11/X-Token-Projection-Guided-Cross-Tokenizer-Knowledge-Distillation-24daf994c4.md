---
title: "X-Token: Projection-Guided Cross-Tokenizer Knowledge Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.21699"
tags: ["X-Token", "跨分词器蒸馏", "知识蒸馏"]
---

# X-Token: Projection-Guided Cross-Tokenizer Knowledge Distillation

提出X-Token通过分词器字符串规则初始化稀疏投影并可选精炼，解决跨分词器蒸馏中的罕见token失败和过保守匹配，在Llama等学生模型上平均准确率最高。

[阅读原文](https://arxiv.org/abs/2605.21699)

## 内容

arXiv:2605.21699v2 Announce Type: replace-cross
Abstract: Cross-tokenizer knowledge distillation allows a student to learn from teachers with incompatible vocabularies while preserving its tokenizer and inference architecture. Existing logit-based methods either supervise only the observed token or match full distributions through strict token partitions and heuristic ranking. We identify two limitations: an uncommon-token failure, where task-critical tokens outside the shared vocabulary are suppressed, and over-conservative matching, where exact string equality discards useful correspondences. We propose X-Token, which addresses both through a sparse projection initialized from tokenizer-level string rules and optionally refined during distillation. P-KL removes the partition and projects the student distribution into the teacher vocabulary; H-KL retains the hybrid loss while relaxing matching through the projection. A token-coverage audit guides the choice between them, and both extend naturally to heterogeneous teachers. Across Llama, OLMo, and Gemma students, X-Token achieves the highest average accuracy in all four teacher-student settings among all evaluated cross-tokenizer methods. Complementary teachers provide a further 1.30-point gain, and both variants are faster than the evaluated cross-tokenizer baselines in matched profiling.
