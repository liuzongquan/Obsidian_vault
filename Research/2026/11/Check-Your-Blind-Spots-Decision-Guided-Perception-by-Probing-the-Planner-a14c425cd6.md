---
title: "Check Your Blind Spots: Decision-Guided Perception by Probing the Planner with Hypothetical Objects"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23030"
tags: ["DGSP", "决策引导感知", "自动驾驶"]
---

# Check Your Blind Spots: Decision-Guided Perception by Probing the Planner with Hypothetical Objects

论文提出决策引导的推测式感知DGSP，以约四分之一像素复现全帧高分辨率感知动作约98%。

[阅读原文](https://arxiv.org/abs/2611.23030)

## 内容

arXiv:2611.23030v2 Announce Type: replace-cross
Abstract: Not every perception error changes the planner's action. Yet adaptive-resolution perception chooses where to spend high-resolution computation from image cues, which can neither reliably point to an object that low resolution missed nor tell which objects matter to the planner. We observe that the planner can say where an object would matter before anything is seen: inserting a hypothetical object at a location tests whether its action would change. Decision-Guided Speculative Perception (DGSP) treats the low-resolution scene and its action as a draft and probes the planner in this way to obtain a decision-sensitivity field, the locations where an unseen object would change the action. Only this field and the support, the detections on which the current action rests, are verified at high resolution, repeatedly until the action is stable. For two planner classes, we prove that DGSP returns exactly the action of whole-frame high-resolution perception if crop detections match whole-frame ones and the crops cover the field, conditions that real images meet approximately. On three driving datasets, it reproduces this action on about 98% of frames with about a quarter of the pixels. At the pixel cost of uniform downscaling, it repairs more of the draft's disagreements with this action, brakes falsely less often, and recovers many more of the decision-relevant objects that the draft misses.
