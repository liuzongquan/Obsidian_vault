---
title: "ChemTriage: Pre-Execution Feasibility and Safety Review of Chemical Synthesis Plans with Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37553"
tags: ["ChemTriage", "化学合成审核", "GPT-5.6 Sol"]
---

# ChemTriage: Pre-Execution Feasibility and Safety Review of Chemical Synthesis Plans with Large Language Models

提出需求台账式工作流ChemTriage对合成方案做执行前可行性审查，三态平衡准确率70.8%，较GPT-5.6 Sol单模型提升11.5个百分点且token成本降23.3%。

[阅读原文](https://arxiv.org/abs/2611.37553)

## 内容

arXiv:2611.37553v1 Announce Type: new
Abstract: Applying a published chemical synthesis in an automated laboratory requires pre-execution review of whether current reagents, apparatus and controls support the proposed run. We evaluated how large language models convert local laboratory records into pre-execution decisions across 102 human-reviewed matched cases from 34 open-access publications, varying one decisive record so that a fixed proposal was supported, unresolved or contradicted. We compared a single-model reviewer (GPT-5.6 Sol), a specialist committee (ChemConsensus) and ChemTriage, a requirement-ledger workflow combining monotone early stopping with selective verification. The two baselines failed on opposite evidence states: across 82 shared cases, ChemConsensus approved 13 supported plans that Sol held, whereas Sol escalated 18 unresolved records that ChemConsensus approved or rejected. Youden's J showed that Sol's escalations barely separated supported from unresolved plans (+3.6 percentage points, pp), whereas ChemConsensus escalated supported plans more often (-16.7 pp). Offline replay of a conflicting selenation trace showed that the committee's fail-open integration rule converted an arbiter rejection into approval. ChemTriage raised balanced three-state accuracy by 11.5 pp over Sol (70.8% versus 59.4%, 96 shared cases) and 27.2 pp over ChemConsensus (73.1% versus 45.9%, 84 shared cases), cutting estimated token cost by 23.3% and 91.4% across all 102 requests. It was the only workflow whose escalation-discrimination interval excluded zero (+23.1 pp), cutting unsupported approvals by 21.8 pp versus ChemConsensus and unnecessary holds by 21.9 pp versus Sol, with zero false rejections (0/67). Isolated quantitative checks reached 93.8-98.4% accuracy, showing that remaining holds on supported plans reflect whole-protocol contextual judgement rather than misread quantities.
