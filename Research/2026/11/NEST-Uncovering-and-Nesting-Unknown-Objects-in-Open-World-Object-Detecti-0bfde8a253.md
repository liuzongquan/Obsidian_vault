---
title: "NEST: Uncovering and Nesting Unknown Objects in Open-World Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32981"
tags: ["NEST", "开放世界检测", "未知物体"]
---

# NEST: Uncovering and Nesting Unknown Objects in Open-World Object Detection

提出NEST发现并归类开放世界检测中的未知物体，提升未知召回与类别归组。

[阅读原文](https://arxiv.org/abs/2611.32981)

## 内容

arXiv:2611.32981v1 Announce Type: new
Abstract: Open-world object detectors aim to localize objects of classes not covered by their training annotations, but most label them only as "unknown". This label tells a system that an object is present but not what it is, while its broader category would allow a more informed decision. We therefore address both uncovering unknown objects and assigning them to the broader categories of a given class taxonomy. For uncovering, we find that most unknown objects are already localized and labeled "unknown" in our base detector, but are discarded during final top-k selection because background receives higher scores. To mitigate this, we propose a class-agnostic ranker that estimates how well each predicted box fits an object and uses these scores to select the final predictions. Across three benchmarks, our detector improves unknown recall by 3.8% to 195.1% relative to the strongest baseline in each task, while maintaining competitive known-class detection. For categorizing, we draw on Euler diagrams, in which the region of a category contains the regions of its members. Our categorizer builds each category's region from the known classes and learns how much room to leave for members it has never seen. On the same detections, it categorizes unknown objects more accurately than existing hierarchical methods. Code is available at https://github.com/TUM-AVS/NEST.
