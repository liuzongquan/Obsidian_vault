---
title: "L\\\"ushi-1840: Building and Probing a Knowledge Cutoff for a Classical Chinese Language Model"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16201"
tags: ["Lüshi-1840", "古汉语模型", "知识截止"]
---

# L\"ushi-1840: Building and Probing a Knowledge Cutoff for a Classical Chinese Language Model

从零训练9.83亿参数古汉语模型Lüshi-1840，用惊讶度探测1840年知识截止。

[阅读原文](https://arxiv.org/abs/2610.16201)

## 内容

arXiv:2610.16201v1 Announce Type: new
Abstract: Language models trained only on text from before a given year are useful for studying hindsight and historical language, but the open collections of pre-modern Chinese carry no publication dates and unreliable dynasty labels. We present L\"ushi-1840, a 983M-parameter model trained from scratch on 12,262 books (1.28B characters) selected as composed before 1840. A first corpus, dated by a common heuristic, in effect ended at 1644 while containing twentieth-century material. We describe the re-dating and cleaning pipeline that replaced it and an audit with markers the pipeline did not use, which still finds later material. On the model side we measure surprisal, relative to a modern reference, on annals compiled after the cutoff. For events after 1840 against events up to 1820 the ratio is 1.38 (95% interval 1.33-1.44), against about 1.00 for modern general-purpose models. In a series of 294M models, adding the later court records lowers the ratio from 1.33 to 1.16, and the two models diverge from the 1820s, where the added records begin. The probe tracks the coverage of sources and does not establish a single cutoff year; none of our probes exposes the audited contamination. Model, book list and scripts will be released.
