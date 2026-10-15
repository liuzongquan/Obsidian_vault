---
title: "Learning Proposition-Level Links from Sentence-Level Supervision for Neuro-Symbolic NLI"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15158"
tags: ["神经符号NLI", "原子链接器", "AMR-SAT"]
---

# Learning Proposition-Level Links from Sentence-Level Supervision for Neuro-Symbolic NLI

提出可训练原子链接器，在无原子级标注下用句子级NLI标签联合预测链接存在性、源选择与关系类型，在SNLI与MNLI上较固定链接基线最高提升27个百分点。

[阅读原文](https://arxiv.org/abs/2610.15158)

## 内容

arXiv:2610.15158v2 Announce Type: replace
Abstract: We study neuro-symbolic natural language inference (NLI) with independently translated propositional representations of the premise and hypothesis. Before symbolic reasoning, the system must infer semantic links between their proposition-level units (atoms). Existing systems based on Abstract Meaning Representation (AMR) and Boolean satisfiability (SAT) identify these links using fixed embedding-based source selection and pretrained sentence-level NLI models not trained for atom-level linking. We introduce a trainable atom linker that jointly predicts link existence, source selection, and relation type. Without atom-pair training annotations, we treat cross-formula link structures as latent and train the linker from sentence-level NLI labels, keeping the translator and SAT reasoner fixed. We evaluate on the full public test splits of Stanford Natural Language Inference (SNLI) and Sentences Involving Compositional Knowledge (SICK), and the matched and mismatched validation splits of Multi-Genre Natural Language Inference (MNLI). Our system improves accuracy by 11.40-27.09 percentage points over a baseline applying sentence-trained NLI models unchanged to atom pairs within the same SAT pipeline. It also improves over the prior fixed-linker AMR-to-SAT system by 8.14-26.32 percentage points on SNLI and both MNLI splits, with a smaller gain on SICK.
