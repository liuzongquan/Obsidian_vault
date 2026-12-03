---
title: "CUAnything: Turning Programmatic Workflows into Computer-Use Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02927"
tags: ["CUAnything", "GUI评测", "AutomationBench"]
---

# CUAnything: Turning Programmatic Workflows into Computer-Use Environments

CUAnything把程序化工作流转为图形工作台，同一任务下API成功率56.17%、GUI仅9.17%。

[阅读原文](https://arxiv.org/abs/2612.02927)

## 内容

arXiv:2612.02927v1 Announce Type: new
Abstract: Programmatic benchmarks provide executable tasks for agents that use APIs or structured tools. Evaluating screenshot-based agents on these tasks requires graphical interfaces that preserve their original success criteria. We introduce CUAnything, a pipeline that builds reusable graphical workbenches from source state and operation metadata for computer-use evaluation and data collection. A semantic contract specifies which operations, state transitions, and visible evidence each interface must preserve. Agents observe screenshots and act through mouse and keyboard inputs. Source graders score the resulting state or submitted answer. We instantiate the pipeline on 600 AutomationBench workflows and 246 OfficeQA questions and check alignment through replay and source grading. In a paired comparison on the 600 AutomationBench workflows, DeepSeek V4.1 Flash completes 56.17% of tasks through the API and 9.17% through the GUI under the evaluated configurations. Increasing the GUI step budget improves partial progress, while many workflows remain incomplete.
