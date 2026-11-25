---
title: "EgoPathBench: Evaluating Zero-Shot Egocentric Waypoint Decision-Making in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.16610"
tags: ["EgoPathBench", "航点决策", "VLM评测"]
---

# EgoPathBench: Evaluating Zero-Shot Egocentric Waypoint Decision-Making in Vision-Language Models

发布第一视角航点决策基准EgoPathBench，十个前沿VLM最高EgoPath Score仅35.6，微调后可升至38.9。

[阅读原文](https://arxiv.org/abs/2609.16610)

## 内容

arXiv:2609.16610v2 Announce Type: replace
Abstract: Widely used spatial-QA benchmarks increasingly motivate embodied navigation, yet evaluate foundation vision-language models (VLMs) through isolated queries about space rather than feasible action sequences in space. However, zero-shot waypoint navigation requires turning spatial understanding into a feasible action sequence: from a single first-person view, a model must jointly ground the target, respect agent-specific clearance, maintain edge-by-edge legality, and stop at the goal. To evaluate this capability, we introduce EgoPathBench, a dataset and five-task benchmark for first-person waypoint decision-making. Each example pairs an egocentric RGB image, a natural-language goal, and numbered visible waypoints, and scores predicted candidate sets or ordered routes against registered 3D scene geometry under task-specific Point or Embodied feasibility graphs. EgoPathBench comprises 31,852 training, 1,345 validation, and 1,111 benchmark questions, with at least one verified reference route for every route question. Across ten foundation VLMs, the highest EgoPath Score is only 35.6. While models often make locally plausible choices and the top model reaches 41.7% success on Point Path, it drops to 10.0% on both Embodied Path and Intent Path, with the remaining nine models below 3% on Embodied Path (and at most 4.0% on Intent Path) -- exposing a sharp gap between local plausibility and complete embodied routes. Beyond evaluation, we construct the EgoPath-SFT training set. Fine-tuning Qwen3.5-4B on EgoPath-SFT raises its EgoPath Score from 3.9 to 38.9, improves closed-loop Isaac Sim execution by 20 percentage points, and transfers consistently to three external spatial benchmarks.
