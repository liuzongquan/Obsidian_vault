---
title: "Jev-ToM: Evaluating Theory of Mind in Typed Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18610"
tags: ["Jev-ToM", "心智理论", "类型化决策模型"]
---

# Jev-ToM: Evaluating Theory of Mind in Typed Decision Models

提出Jev-ToM，在11117道题上比较五类类型化决策模型与七个生成式基线，TypeSafe Jev取得73.2%源均衡准确率并在六项能力中排前二。

[阅读原文](https://arxiv.org/abs/2610.18610)

## 内容

arXiv:2610.18610v1 Announce Type: cross
Abstract: Dialogue and collaborative assistants repeatedly judge what a partner knows, believes, or intends. Typed decision models offer a potential alternative to generative large language models for bounded Theory of Mind (ToM) selection. We present Jev-ToM, comparing five typed decision models and seven generative baselines on 11,117 English text questions from nine ToM benchmarks across six capability groups. TypeSafe Jev reaches 73.2% source-balanced accuracy including native controls and ranks first or second across all six capabilities, leading beliefs, goals/desires/intentions, and emotions. Other typed models show distinct strengths across tasks. Separate resource comparisons suggest that Jev could reduce the cost and waiting time of repeated ToM selection. Confidence-based selection remains benchmark-dependent, and supplied reasons can repair errors or overturn correct answers depending on their attachment. Candidate expansion reveals distinct selection and output-validity problems. Related-question cues account for most of Jev's downstream gains, with task-dependent effects from predicted states. The findings motivate testing Jev as a ToM selection component in assistants, with task-specific confidence calibration, candidate design, and output validation as integration priorities.
