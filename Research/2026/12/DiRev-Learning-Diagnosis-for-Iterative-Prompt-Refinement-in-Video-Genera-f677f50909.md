---
title: "DiRev: Learning Diagnosis for Iterative Prompt Refinement in Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03782"
tags: ["DiRev", "提示词迭代", "视频生成"]
---

# DiRev: Learning Diagnosis for Iterative Prompt Refinement in Video Generation

DiRev用修订记录训练9B多模态模型诊断视频问题并改写提示，诊断F1达57.39%，评测调用次数显著减少。

[阅读原文](https://arxiv.org/abs/2612.03782)

## 内容

arXiv:2612.03782v1 Announce Type: new
Abstract: Iterative prompt refinement improves instruction adherence and video quality through feedback on generated videos. Some methods obtain detailed reports through costly calls to large models, while others use scalar scores that offer little guidance on what to correct. Even these detailed reports can contain omissions and false positives, leading to ineffective revisions and unnecessary regeneration. We introduce DiRev, which builds supervision from refinement records that link issue reports and prompt revisions to their corresponding videos. For prompt revision, we supervise reasoning traces and revised prompts from selected branches whose final videos pass verification against the original request, and we give greater training weight to revision spans. To broaden diagnostic coverage, we retain reports from all branches and supplement teacher annotations with screened student detections. We apply an adapted Symmetric Cross-Entropy loss to issue content to limit overfitting to false positives. We jointly train a 9B multimodal model for both tasks and then apply diagnostic preference learning with supervised regularization on hard cases. On 100 videos with human-verified reference issues, DiRev achieves a diagnostic F1 of 57.39%, exceeding the teacher's 54.70%. DiRev achieves the highest overall scores with the fewest model calls among the compared iterative methods on FilmBench and T2V-CompBench, using 57.4-90.2% fewer calls on FilmBench.
