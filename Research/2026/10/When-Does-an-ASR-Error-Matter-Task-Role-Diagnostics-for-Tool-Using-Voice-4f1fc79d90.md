---
title: "When Does an ASR Error Matter? Task-Role Diagnostics for Tool-Using Voice Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17619"
tags: ["ASR错误", "语音智能体", "工具调用"]
---

# When Does an ASR Error Matter? Task-Role Diagnostics for Tool-Using Voice Agents

提出SpeechEvalX诊断协议，评估ASR错误对工具调用任务的影响，数字和否定编辑损失最大。

[阅读原文](https://arxiv.org/abs/2610.17619)

## 内容

arXiv:2610.17619v1 Announce Type: new
Abstract: In cascaded voice agents, ASR errors can have markedly different downstream consequences: a small transcription error may leave a tool call unchanged or alter its intent or arguments. Conventional word error rate (WER), however, does not capture these differences. We introduce SpeechEvalX, a paired diagnostic protocol that evaluates how task roles affected by ASR errors influence structured tool calls. Controlled edits are matched by source utterance, edit count, and operation, while task-role labels are compared with lexical severity, BERT cosine distance, Semantic-WER, and binary criticality. Across 594 source utterances, joint call accuracy falls from 82.3% with reference transcripts to 71.9-74.9% across three ASR front ends. Number and negation edits cause 21.9-25.7 percentage-point losses, versus 1.4-2.9 points for control edits. Detailed task-role labels improve source-grouped ROC-AUC from 0.73 to 0.78 over binary criticality, showing that downstream impact depends strongly on the task role affected.
