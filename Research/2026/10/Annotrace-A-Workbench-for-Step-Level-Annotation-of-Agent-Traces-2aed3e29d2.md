---
title: "Annotrace: A Workbench for Step-Level Annotation of Agent Traces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23284"
tags: ["Annotrace", "轨迹标注", "多智能体"]
---

# Annotrace: A Workbench for Step-Level Annotation of Agent Traces

发布支持六种轨迹格式的步骤级标注工作台，实现人机联合标注，两模型标注一致性91%。

[阅读原文](https://arxiv.org/abs/2610.23284)

## 内容

arXiv:2610.23284v3 Announce Type: replace
Abstract: Every study of why LLM agents fail begins by labelling traces by hand, and every such study builds its own throwaway tool. Observability platforms record agent traces but offer no structured labelling; annotation tools label text but have no notion of a step, a delegation or a tool call, leaving it unclear what the smallest unit of execution to label should be. Annotrace reads six trace formats, including OpenTelemetry GenAI, LangSmith and Langfuse, and turns each run into an ordered, nested list of steps. The annotator writes their own labelling codebook; a frontier model proposes a starting set from a sample of their own traces, answers first, and is asked exactly the questions the human is asked, making annotation a joint human-AI process. Annotrace measures agreement between any two annotators, human or AI. On a multi-agent question-answering corpus it reproduces a previous manual effort's 235 annotation units exactly, and two models labelling the same traces agree 91% of the time at $\kappa = 0.82$.
