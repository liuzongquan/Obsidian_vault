---
title: "What Transfers from Judging Grasps? Graded Action Assessment as Pre-Training for Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35161"
tags: ["AAPT", "VLA预训练", "LIBERO-Plus"]
---

# What Transfers from Judging Grasps? Graded Action Assessment as Pre-Training for Vision-Language-Action Models

提出动作评估式预训练AAPT，让VLM评判候选抓取并给出分级可行性分数，零样本LIBERO-Plus达88.8%。

[阅读原文](https://arxiv.org/abs/2611.35161)

## 内容

arXiv:2611.35161v1 Announce Type: cross
Abstract: Vision-language-action (VLA) policies inherit their visual and spatial understanding from a pre-trained vision-language backbone, yet further pre-training with descriptive robot objectives such as embodied visual question answering yields little downstream benefit. We ask whether an evaluative objective, judging which of several nearby candidate actions is physically viable, transfers better. We introduce Action Assessment Pre-Training (AAPT), which trains a VLM to assess a scene and a candidate grasp, given as a 6-DoF pose and a gripper width, generate a physical reasoning trace about the contact geometry, and output a graded viability score. Candidates are synthesized around annotated successes, so many comparisons involve near-misses that differ by millimeters or degrees. After pre-training, the assessment interface is discarded and only the backbone initializes the policy. Controls on identical candidates and matched seeds probe what transfers. Graded targets beat a predictive control supervised by simulated collision and stability outcomes on every seed, a ranking reward adds a gain that compute-matched continued training does not reproduce, and breaking the correspondence between a candidate and either its trace or its score removes the gain in seed-1 alignment diagnostics. Across two VLA pipelines, AAPT reaches $88.8\%$ on zero-shot LIBERO-Plus and $4.54$ on CALVIN ABC$\rightarrow$D, gains most under camera and sensor perturbations, and with half of the demonstrations already exceeds a base policy trained on all of them.
