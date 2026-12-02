---
title: "Fit-o3: Spatio-Temporally Grounded Action Quality Assessment in Fitness Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01826"
tags: ["Fit-o3", "动作质量评估", "时空定位"]
---

# Fit-o3: Spatio-Temporally Grounded Action Quality Assessment in Fitness Videos

提出时空定位式动作质量评估任务与Fit-o3模型，在健身视频中定位错误并提供纠正建议。

[阅读原文](https://arxiv.org/abs/2612.01826)

## 内容

arXiv:2612.01826v1 Announce Type: new
Abstract: Execution errors in fitness videos often involve subtle deviations in posture or joint coordination at specific phases of a movement. Existing action quality assessment (AQA) methods mainly provide holistic scores or textual feedback, with limited visual evidence of when and where errors occur. Linking corrections to this evidence helps learners review the affected movement and make targeted adjustments on their next attempt. Conventional video grounding uses a language query to specify the event to localize. We therefore introduce Spatio-Temporal Grounded Action Quality Assessment (STG-AQA), which requires a model to identify execution errors from video, ground each error in time and on the body, and provide an overall quality judgment and a correction for each error. To support this task, we construct the STG-AQA benchmark from EgoExo-Fitness and the Qualcomm Exercise Video Dataset (QEVD), aligning error descriptions, temporal intervals, body-region boxes, and corrective feedback under a common evaluation protocol. For this task, we propose Fit-o3, a vision-language model (VLM) that presents visual evidence for each reported error before issuing an overall judgment and recommending how to correct each error. We teach this assessment structure through supervised fine-tuning (SFT) and refine the model with group relative policy optimization (GRPO) using a Grounded Assessment Reward (GAR) defined over pass/fail accuracy, temporal error localization, body-region localization, and report format. Fit-o3 surpasses all evaluated open-source baselines in joint spatio-temporal error localization and on two of the three corrective feedback metrics.
