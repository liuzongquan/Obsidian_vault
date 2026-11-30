---
title: "HandContextLLM: Task-Aware Evidence Selection for Continuous Hand-Task Understanding and Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36854"
tags: ["HandContextLLM", "sEMG", "手部任务"]
---

# HandContextLLM: Task-Aware Evidence Selection for Continuous Hand-Task Understanding and Forecasting

提出传感器-语言模型HandContextLLM，按查询角色选择任务相关证据，在自建多模态可穿戴基准上改善当前动作理解与下一动作预测。

[阅读原文](https://arxiv.org/abs/2611.36854)

## 内容

arXiv:2611.36854v1 Announce Type: new
Abstract: Interactive wearable agents operating in continuous hand-object tasks must infer not only the current motion, but also its position in the task flow and the likely next action. In this setting, the relevant evidence is query-dependent: current-action understanding, task-stage localization, and next-action forecasting may require different sensor and contextual inputs. We present HandContextLLM, a sensor-language model for continuous hand-task understanding and forecasting. The model combines IMU/sEMG sensor encoders, predicted rolling memory built from its previous outputs, and a frozen Task-Aware Context Selection policy that selects task-relevant evidence according to the query role. We evaluate HandContextLLM on HandContext, a benchmark constructed from self-collected multimodal wearable data and covering current-action understanding, task-stage localization, and conditional next-action forecasting. The results indicate that predicted memory helps recover task progress, sEMG provides useful cues for conditional forecasting, and task-aware evidence selection improves aggregate headline performance relative to fixed input configurations. These findings support sensor-language designs that treat evidence selection as part of task-level context reasoning rather than as a fixed preprocessing choice.
