---
title: "SignVerse-2M: A Two-Million-Clip Pose-Native Universe of 55+ Sign Languages"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.01720"
tags: ["SignVerse-2M", "手语数据集", "DWPose"]
---

# SignVerse-2M: A Two-Million-Clip Pose-Native Universe of 55+ Sign Languages

发布约200万段姿态级手语片段数据集，覆盖55种以上手语，并给出文本到姿态基线。

[阅读原文](https://arxiv.org/abs/2605.01720)

## 内容

arXiv:2605.01720v4 Announce Type: replace-cross
Abstract: Large-scale sign language resources usually pair RGB videos with text and support recognition, translation, and generation. However, RGB frames contain backgrounds, clothing, and other appearance information unrelated to signing motion. Representing the videos as whole-body keypoints such as DWPose removes much of this variation, produces a compact description of body, hand, and facial movement, and matches the input used by recent pose-guided video models. Existing datasets do not provide this representation at scale for in-the-wild sign language videos. We present SignVerse-2M, a multilingual dataset containing approximately two million pose clips from more than 55 sign languages. We process publicly available sign language videos with a shared DWPose pipeline, representing body, hand, and facial motion in the same keypoint format across all clips. The source videos include diverse signers, viewpoints, and recording environments. We also release the processing pipeline, task definitions, and SignDW Transformer baselines. Experiments show that the data supports multilingual text-to-pose modeling and that the generated poses can directly drive several recent pose-conditioned rendering systems.
