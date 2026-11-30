---
title: "CHiLLER: Calibrated Human-in-the-Loop Short-Answer Grading with Grounded Feedback"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36012"
tags: ["CHiLLER", "自动评分", "人在回路"]
---

# CHiLLER: Calibrated Human-in-the-Loop Short-Answer Grading with Grounded Feedback

提出本地部署的开源权重LLM人机协同短答评分系统CHiLLER，基于置信度路由、token归因与材料检索反馈。

[阅读原文](https://arxiv.org/abs/2611.36012)

## 内容

arXiv:2611.36012v1 Announce Type: new
Abstract: Large Language Models (LLMs) offer promising capabilities for automated grading, but their adoption in educational assessment raises concerns about grading reliability, transparency, and student data privacy. We present CHiLLER, an on-premise, human-in-the-loop grading system built on open-weight LLMs. The system combines calibrated confidence-based routing, which selectively defers uncertain predictions to teachers, with gradient-based token attribution and retrieval-grounded feedback from course materials. Teachers can inspect predictions, adjust grades, and provide corrections for subsequent model adaptation. Evaluated on 180 held-out student answers, the system routes only 16.1% of answers for human review while capturing 75% of large grading errors. By integrating selective grading, explainability, and source-grounded feedback in a locally deployable architecture, CHiLLER offers a practical approach to AI-assisted assessment that preserves teacher oversight and avoids transmitting student data to external providers.
