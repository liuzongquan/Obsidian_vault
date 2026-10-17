---
title: "WorkflowPerturb: Calibrated Stress Tests for Evaluating Multi-Agent Workflow Metrics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.17990"
tags: ["工作流评测", "指标校准", "多Agent"]
---

# WorkflowPerturb: Calibrated Stress Tests for Evaluating Multi-Agent Workflow Metrics

发布含4973条黄金工作流与44757个扰变体的基准，用于校准多Agent工作流评估指标的敏感度。

[阅读原文](https://arxiv.org/abs/2602.17990)

## 内容

arXiv:2602.17990v4 Announce Type: replace
Abstract: Multi-agent LLM systems that generate structured workflows from natural-language requests are now deployed in production across cloud automation, DevOps, and enterprise orchestration. Operating them exposes a recurring change-management problem. Routine updates, such as re-running an input, swapping the LLM, or refactoring an agent's prompt or orchestration code, often produce workflows that differ substantially from validated references. Engineers then lack a principled way to decide whether a change is safe to ship. Automatic workflow evaluation is the natural tool, but in practice metric scores are poorly calibrated, and a numeric change rarely communicates the severity of the underlying degradation. We introduce WorkflowPerturb, a controlled benchmark that applies realistic, graded perturbations to golden workflows. It contains 4,973 golden workflows and 44,757 perturbed variants across three perturbation types (Missing Steps, Compressed Steps, Description Changes) at severities of 10%, 30%, and 50%. We benchmark multiple metric families, analyzing their sensitivity and calibration using expected score trajectories and instance-level alert rates. Our results characterize systematic differences across families and support severity-aware interpretation of workflow evaluation scores in change-management settings. WorkflowPerturb is publicly available at https://huggingface.co/datasets/microsoft/WorkflowPerturb .
