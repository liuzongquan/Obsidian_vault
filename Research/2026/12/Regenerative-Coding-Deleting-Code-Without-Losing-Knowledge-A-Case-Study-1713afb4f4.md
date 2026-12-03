---
title: "Regenerative Coding: Deleting Code Without Losing Knowledge? A Case Study with babregen and Local Small Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.17197"
tags: ["babregen", "再生式编码", "小模型"]
---

# Regenerative Coding: Deleting Code Without Losing Knowledge? A Case Study with babregen and Local Small Language Models

案例研究再生式编码，用本地小模型依据记录与评估重建被删除模块，较大模型每次首轮即通过验收。

[阅读原文](https://arxiv.org/abs/2610.17197)

## 内容

arXiv:2610.17197v3 Announce Type: replace-cross
Abstract: This report presents a case study of regenerative software, a concept that Fowler introduced: a module of a program is deleted and rebuilt by local small language models from the records of the module, its public signatures and docstrings, and the source of its
durable evaluations. The open-source tool babregen implements the seven primitives of Fowler in an approach that is referred to as regenerative coding. The primitives keep the intent, the architecture, and the evaluations of a module as durable records. A static
check compares these records with the source code. A mutation analysis and a strict acceptance rule test the strength of the
evaluations. No generation of a module has access to the old code. Two human steps examine the surviving mutants and the rejected
regenerations, so that the causes of a failure can be traced. In the study, two local small language models rebuilt working modules:
the larger model was accepted at the first attempt in every run, the smaller one after a repair in every run but one. The acceptance
rule rejected one rebuild that violated a documented input contract. A check after the freeze found that one accepted rebuild exposed
an additional name through a star import. The results indicate that the knowledge that the evaluations exercise can outlive the
implementation. Whether this holds for the knowledge that the maintenance of a mature module needs remains open. The contributions are
(1) the tool, which maps each primitive to a record, checks, and a command, (2) a protocol for a deletion test and its results, (3)
two human steps as commands, (4) a comparison of drafted records with records that the maintainer authored or approved, and (5) a
worked example in an executable manuscript.
