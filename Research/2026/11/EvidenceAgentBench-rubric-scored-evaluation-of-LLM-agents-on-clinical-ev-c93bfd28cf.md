---
title: "EvidenceAgentBench: rubric-scored evaluation of LLM agents on clinical evidence synthesis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37125"
tags: ["临床证据合成", "LLM评测", "Cochrane"]
---

# EvidenceAgentBench: rubric-scored evaluation of LLM agents on clinical evidence synthesis

发布EvidenceAgentBench，用65个Cochrane新系统综述的PICO问题与评分细则评测临床证据合成智能体。

[阅读原文](https://arxiv.org/abs/2611.37125)

## 内容

arXiv:2611.37125v1 Announce Type: cross
Abstract: Clinicians increasingly ask language models what the evidence says about a treatment, and agents that search the literature are now practical. Whether their answers match the best available synthesis, and state its certainty correctly, is rarely measured. EvidenceAgentBench is a benchmark of 65 clinical PICO questions from 50 Cochrane systematic reviews published between July and October 2026, newer than the published training cut-offs of major commercial models. An agent searches PubMed and Europe PMC and submits a structured answer, which an LLM judge grades criterion by criterion against an item-specific rubric: direction, estimate, GRADE certainty and its wording, harms, and penalties such as unretrieved citations and overclaiming. All inference and grading run locally. For four open-weight agents (780 Open and 160 Clean-room rollouts), mean Open scores, where the review can be found, were 0.839 to 0.895; no pair of agents could be ranked, and certainty-matched wording was the most frequent loss (19% to 33% of rollouts), worded too strongly in 78% of those answers. Answers that read the review failed in 2.3% of cases, against 29.8% of those that never retrieved it. With the review hidden and the tools stopped at its search date, scores fell to 0.320 to 0.570, and a run with twice the message budget showed that the Clean-room ranking depends on the budget. A second judge from another model family agreed with the first on 94% of Open criterion decisions and left the wording result unchanged; one penalty, for citing an irrelevant source, carried most of the disagreement and moved agent rankings. The rubrics are author-drafted: their physician review is under way and blinded physician grading of 52 answers frozen in advance is planned, under a pre-specified protocol; both will be reported in a revised version. Code, items, rubrics and most transcripts are openly released.
