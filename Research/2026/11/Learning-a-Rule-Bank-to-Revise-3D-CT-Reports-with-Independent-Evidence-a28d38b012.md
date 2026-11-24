---
title: "Learning a Rule Bank to Revise 3D CT Reports with Independent Evidence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28281"
tags: ["规则库", "3D CT报告", "报告修订"]
---

# Learning a Rule Bank to Revise 3D CT Reports with Independent Evidence

提出学习可执行规则库的智能体，用独立影像证据修订3D CT报告并保持句子可追溯。

[阅读原文](https://arxiv.org/abs/2611.28281)

## 内容

arXiv:2611.28281v1 Announce Type: cross
Abstract: Vision--language models can generate fluent radiology reports from 3D chest CT scans, yet they may still omit abnormalities or misstate findings. Independent image analysis using models separate from the report model provides additional observations, but acting on uncertain evidence may introduce new errors. We propose an agent system that learns a revision policy represented as an executable rule bank for each report model. Inspired by experience banks, the agent proposes and refines rules using revision outcomes across development cases. During inference, the retained rules guide local edits using independent classifier predictions and quantitative image measurements without retraining the report model. Unedited sentences are preserved, and each change is linked to the rule that triggered it. On CT-RATE, revision increases CE-F1 by 11.5 points for SelfCue-KD and 0.9 points for NV-Reason-CT, with gains across five draft-sampling seeds. SelfCue-KD's CT-FineBench score also increases by 15.2 points. Draft-only rule learning yields limited gains, while the two image-evidence sources provide complementary benefits for abnormality detection. Measurements also supply numerical details missing from the drafts. These results support learning model-specific rules to control how independent image evidence informs report revision. Code is available at https://github.com/renjie-liang/CT-RuleBank.
