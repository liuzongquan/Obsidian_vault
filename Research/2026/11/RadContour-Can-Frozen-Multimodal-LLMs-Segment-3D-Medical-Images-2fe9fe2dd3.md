---
title: "RadContour: Can Frozen Multimodal LLMs Segment 3D Medical Images?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36109"
tags: ["RadContour", "3D医学分割", "冻结MLLM"]
---

# RadContour: Can Frozen Multimodal LLMs Segment 3D Medical Images?

RadContour无需训练，将冻结多模态大模型变为文本提示3D医学分割器，在17个基准零样本评测。

[阅读原文](https://arxiv.org/abs/2611.36109)

## 内容

arXiv:2611.36109v1 Announce Type: new
Abstract: Segmenting anatomies and pathologies in 3D medical images underpins diagnosis, treatment planning, and disease monitoring. Yet dense 3D labels are among the scarcest data in medicine, and segmentation models trained on them generalize poorly beyond their training distribution. General-purpose Multimodal Large Language Models (MLLMs) are not trained to segment volumes, but they already know much of the anatomy and radiology a clinician describes in words. We present RadContour, a training-free pipeline that turns a frozen MLLM into a text-prompted 3D segmenter of CT, MRI, and PET volumes, drawing outlines on slices, much as radiologists contour a lesion. The MLLM is the only vision component. It plans the target from a free-text prompt, localizes it in 3D from coarse to fine, and traces closed outlines on a few keyframes. Deterministic geometry then assembles the outlines into a 3D mask. We evaluate RadContour zero-shot on 17 public CT, MRI, and PET benchmarks spanning 923 volumes. On nine tumor and lesion benchmarks, RadContour matches the mean Dice of the trained state of the art on identical cases (58.7 vs. 58.4) and more than doubles that of every other trained text-promptable model. On soft-tissue sarcoma, it nearly doubles the Dice of the best trained model (76.5 vs. 39.3). Across 25 backbone MLLMs, accuracy follows backbone strength with an unchanged pipeline.
