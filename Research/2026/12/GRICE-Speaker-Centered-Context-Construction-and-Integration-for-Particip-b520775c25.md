---
title: "GRICE: Speaker-Centered Context Construction and Integration for Participant Grounding in Multimodal Social Interaction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01702"
tags: ["GRICE", "参与者定位", "多模态社交"]
---

# GRICE: Speaker-Centered Context Construction and Integration for Participant Grounding in Multimodal Social Interaction

提出以说话人为中心的多模态框架GRICE，通过敏感度引导整合社交线索以定位对话参与者。

[阅读原文](https://arxiv.org/abs/2612.01702)

## 内容

arXiv:2612.01702v1 Announce Type: new
Abstract: For an AI system to participate effectively in a multiparty interaction, it must determine who is communicating with whom and which participant an utterance refers to. Existing approaches expose a unified predictor to heterogeneous social cues, leaving their influence on participant grounding largely implicit. This raises a central question: \emph{once social evidence has been observed and attributed, how should the functional roles of different signals in participant grounding be represented and integrated?} Motivated by theories of communicative inference in which available information can contribute differently to the same referential decision, we propose \textbf{GRICE}, a structured speaker-centered framework for multimodal participant grounding. Its Speaker-Centered Context Potential organizes noisy, temporally distributed speaker-related interactions into a normalized candidate-level context potential. Sensitivity-Guided Referential Integration then incorporates this potential as a task-calibrated correction to VLM candidate log-odds, with a jointly learned nonnegative sensitivity controlling its influence. This discriminative rule makes the contributions of multimodal content and interaction context explicit without assuming disjoint observations or a generative factorization. Across MMSI and OnlineMMSI, GRICE improves its matched backbone in all 36 evaluated settings. Controlled analyses link these gains to speaker-centered context construction and learned candidate-space integration rather than to simply adding social cues to the input.
