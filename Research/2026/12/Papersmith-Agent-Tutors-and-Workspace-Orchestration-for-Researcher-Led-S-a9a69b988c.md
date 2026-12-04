---
title: "Papersmith: Agent Tutors and Workspace Orchestration for Researcher-Led Scientific Paper Production"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04686"
tags: ["Papersmith", "科研Agent", "引用校验"]
---

# Papersmith: Agent Tutors and Workspace Orchestration for Researcher-Led Scientific Paper Production

提出以智能体导师与审批门辅助研究者撰写论文的框架，462条引用逐字定位到源摘要，验证为质性经验报告。

[阅读原文](https://arxiv.org/abs/2612.04686)

## 内容

arXiv:2612.04686v1 Announce Type: cross
Abstract: Orchestration frameworks built on large language model agents now take a research idea all the way to a manuscript, often with little or no human participation. This automation turns the researcher into the reviewer of a finished draft: claims reach the text without a verifiable source, the decisions that shape the work are taken inside an opaque run, and nothing helps the researcher understand the concepts, mathematics and experiments the paper reports. This work introduces Papersmith, a workspace-orchestrated framework that supports the researcher, instead of replacing them, throughout the construction of a scientific paper, through three components. (i) Agent tutors, judges and approval gates: tutors help shape the idea, discuss the mathematics and the experimental design, and assess the researcher's understanding and the design's maturity; judges criticize each artefact; and the dashboard holds the proof of concept, the novelty decision and each proposal revision for approval. (ii) A verbatim-evidence substrate: every citation in the manuscript carries a verbatim quote that a deterministic checker locates in its ingested source. (iii) Decoupled workspace orchestration: a command-line orchestrator runs every skill of the cycle, experiments included, as a separate workspace whose product stays on disk. The validation is a qualitative experience report, with no rate measured, on two real workspaces, this paper's own and an anonymized experimental study, plus a tutor turn from a third. It shows that the 462 quotes of the paper's atlas are located verbatim in their source abstracts, that each gate decision is recorded with its rationale and date, and that a tutor turn records its hint, its question and an assessment of the researcher's understanding. Papersmith places the agents beside the researcher as tutors, keeping the researcher's understanding at the centre of paper production.
