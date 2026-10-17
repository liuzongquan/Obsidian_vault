---
title: "A Self-Improving Agent that Grows its Own DSL: Oracle-Free Operator Induction for Exact Question Answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20809"
tags: ["DSL自扩展", "算子归纳", "精确问答"]
---

# A Self-Improving Agent that Grows its Own DSL: Oracle-Free Operator Induction for Exact Question Answering

论文让单一冻结模型在无奖励无答案键下自造 DSL 算子，准入规则在独立参照下拒绝了全部 138 个有缺陷算子变体。

[阅读原文](https://arxiv.org/abs/2610.20809)

## 内容

arXiv:2610.20809v1 Announce Type: new
Abstract: A self-improving agent has to decide which new skills to keep, and in practice it keeps whatever earns a high reward, convinces a judge model, or compresses its library, even when the skill is wrong. That is fine until the answers have to be exactly right: over a table of transactions, a total is either right or wrong. We ask a harder question: can an agent grow what it can compute with no reward, no judge, and no answer key, and still be exactly right? A single frozen model runs two nested loops over a small, exact domain-specific language (DSL). The inner loop answers new questions only when two independently written expressions agree on every record. The outer loop discovers its own missing capability and authors an operator for it, admitted only when an independent second implementation agrees and the result obeys a conservation law, all without ground truth. The inner loop roughly triples the answerable-question set, and the outer loop self-extends on disjoint starting sets, inventing operators outside the starting closure; a no-induction control answers none of the new questions. The admission rule is empirically sound: it rejects 138 of 138 buggy operator variants under an independent reference, even one written by a different model family, where the admit-if-it-runs, self-consistency, and compression signals the field relies on admit most of them. Unmodified, the same mechanism self-extends on two further domains with unrelated schemas, business-ledger and clinical-encounter question answering, growing their answerable sets more than tenfold and nearly twentyfold. The loop transfers across model families too: run with further proposers, the gate stays sound and independent families self-extend comparably, with only the induction yield tracking each proposer's DSL fluency.
