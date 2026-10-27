---
title: "Heard Enough to Act: Early Tool Calling in Spoken Dialogue Systems"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34653"
tags: ["早期工具调用", "语音对话", "τ²-bench"]
---

# Heard Enough to Act: Early Tool Calling in Spoken Dialogue Systems

构建带最早可执行点标注的语音对话数据（2.67万段、786小时），训练全模态模型在听的同时发起工具调用，平均提前1.1-2.0秒。

[阅读原文](https://arxiv.org/abs/2610.34653)

## 内容

arXiv:2610.34653v1 Announce Type: new
Abstract: Latency-sensitive spoken agents must know not only which tool to call, but also when they have heard enough to act. Waiting for the turn to complete delays execution even when the request is already actionable. However, neither existing spoken agents nor spoken dialogue corpora define the earliest point at which a request becomes actionable. We introduce a synthetic spoken-dialogue pipeline that provides earliest-actionable-point supervision, marking when the observed speech grounds a tool and its required arguments. Through controlled task generation, speech synthesis and alignment, and gated annotation, we construct 26,694 dialogues totaling 786 hours across 48 domains, with disjoint training and test argument values. We additionally create an audio rendering of $\tau^2$-bench for external evaluation. We train an omni-modal language model on this corpus, enabling causal, chunk-level decisions and partial-transcript generation for downstream call completion. The model achieves tool-state macro-F1 scores of 0.48 and 0.47 on held-out dialogues and the external benchmark, respectively. For correct calls, the estimated mean lead over a turn-end cascade, using the same formatter, is 1.8-2.0 seconds in-domain and 1.1 seconds on $\tau^2$-bench. These results demonstrate a data-driven path toward spoken agents that act while listening. We will open-source the pipeline and the training scripts.
