---
title: "When Model Rankings Move Without Model Change: A Registered Audit of Evaluation Contracts in Neural Prediction Pipelines"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04099"
tags: ["评测审计", "排名翻转", "DocRE"]
---

# When Model Rankings Move Without Model Change: A Registered Audit of Evaluation Contracts in Neural Prediction Pipelines

审计评估契约对模型排名的影响，发现仅更换gold即可反转方法排序，提出聚合多契约并声明并列的审计式评估读数AER。

[阅读原文](https://arxiv.org/abs/2611.04099)

## 内容

arXiv:2611.04099v2 Announce Type: replace
Abstract: Evaluation reports cite sliced differences, most prominently the intra-inter gap in document-level relation extraction (DocRE), as capability evidence. Such gap readings are joint properties of models and evaluation contracts: scoring function, gold version, threshold, output format, and prompt language. With predictions frozen, switching only the gold reverses a method ordering (+0.0363, CI excluding zero; retrained stand-ins), leaving it tie-level. The flip survives Holm correction (exploratory tier); ten of thirteen flips share one contrast (fixed vs decoded threshold). Rename-only revisions cannot move a reading (Delta = 0); re-annotation moves it +0.862 UD points. We formalize this as an evaluation leverage account centered on a rank-flip condition. Constructively, the audited evaluation reading (AER; post-freeze) aggregates a comparison over declared contracts, declares ties when they disagree, prescribes seeds, and filters unverifiable settings. On WMT19 it is indistinguishable from the best single contract at the exploratory, convention-stable margin epsilon = 0.10 (chosen post-freeze); its tie declarations cover every contract-induced flip (14/14), at a priced false-tie cost (66.1%/88.0% of declared ties; single contracts: 58.7-71% de-en, 86-91% zh-en). Coverage drops to 73% held out and 3/13 on the denser DocRE registry (declare-tie-if-any-flip: 89%): the guarantee is grid-specific. Evidence spans DocRE, HacRED, a UD probe, released gold revisions, and a replication. Failed preregistered predictions are retained as boundaries. A 5% violation gate bounds survivor-selection bias. We release EvalLever, a registered audit workflow (147 amendments, tiered status). On a three-judge WMT19 grid its ensemble suppresses part of the sign instability (13-15 to 9; one preregistered criterion fails).
