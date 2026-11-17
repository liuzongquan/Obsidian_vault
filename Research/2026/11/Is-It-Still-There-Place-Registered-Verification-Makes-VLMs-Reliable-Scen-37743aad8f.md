---
title: "Is It Still There? Place-Registered Verification Makes VLMs Reliable Scene-Change Detectors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18734"
tags: ["STILL", "场景变化检测", "VLM"]
---

# Is It Still There? Place-Registered Verification Makes VLMs Reliable Scene-Change Detectors

提出STILL把场景变化检测重构为配准位置上的目标验证，SceneDiff主指标从24.0提升至37.8。

[阅读原文](https://arxiv.org/abs/2611.18734)

## 内容

arXiv:2611.18734v1 Announce Type: new
Abstract: A robot that returns to a space must tell which objects were added, removed or moved since its last visit, while its trajectory, viewpoints and lighting differ between the two visits. We find that multi-image vision-language models (VLMs) fail at this task mainly because they cannot find the place where an object was. A VLM recognises what each frame shows but cannot check whether an object is still at its place in the other capture. It therefore reports objects that only one capture shows and misses most removed and moved objects. We propose STILL, which reformulates change detection as object verification at a registered place. 3D geometry registers the place of each change hypothesis in the other capture, and one VLM answers, from a scene view and a local place view, whether the object is still at that place, trained with supervision of the same form. Under the official SceneDiff protocol, STILL raises the main metric obj/sc AP from 24.0 to 37.8, and from 11.6 to 20.6 on the egocentric kitchen subset without any kitchen training data. It improves F1 by more than 21 points over a VLM fine-tuned on the same annotations and adds only about 11% to the runtime.
