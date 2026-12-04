---
title: "AffordCraft: Scalable Construction of Task-Ready Simulation Assets from Single Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.06643"
tags: ["AffordCraft", "仿真资产生成", "机器人学习"]
---

# AffordCraft: Scalable Construction of Task-Ready Simulation Assets from Single Images

论文提出 AffordCraft，用检索替代生成从单张图像构建可用于仿真的铰接物体资产，2000 张图中 1713 张有效。

[阅读原文](https://arxiv.org/abs/2610.06643)

## 内容

arXiv:2610.06643v3 Announce Type: replace-cross
Abstract: Robot learning in simulation depends on the objects the simulator offers. Many tasks need objects with separate parts, joints that allow the required motion, and physical properties that remain valid under contact. Existing methods recover this structure for every image: generative models predict parts and joints that mostly fail to settle or move in simulation, and general-purpose agents need a long session of model calls for each photograph. AffordCraft builds such an asset from a single RGB image and a task instruction by retrieval instead of generation: it locates the object and the part to operate, selects a matching entry from a library of articulated assets, and fits it to the image while keeping its parts and joints intact. Without any box or mask marking the object, AffordCraft produces a physically valid asset for 1,713 of 2,000 photographs from 31 categories, task-ready for 53.5% of those labeled. Five generative methods pass on at most 47% of the same photographs and need 6 to 97 times our median GPU time per valid asset. On 50 cluttered images, 162 of 237 annotated objects pass the same test after automatic detection. Growing the library from 141 to 11,372 entries needs no change to the method and raises category coverage from 46% to 100% and the label agreement of category-blind top-1 retrievals from 18% to 51%. We also build manipulation tasks from the constructed assets, with single objects and in composed scenes; policies trained on scripted demonstrations complete both kinds in simulation from initial states unseen in training.
