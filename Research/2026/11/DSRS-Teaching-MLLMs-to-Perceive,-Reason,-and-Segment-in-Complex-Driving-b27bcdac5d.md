---
title: "DSRS: Teaching MLLMs to Perceive, Reason, and Segment in Complex Driving Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06160"
tags: ["DSRS", "驾驶场景推理分割", "DSRS-Net"]
---

# DSRS: Teaching MLLMs to Perceive, Reason, and Segment in Complex Driving Scenes

提出驾驶场景推理分割任务DSRS并建基准，设计融合几何特征的DSRS-Net架构提升复杂驾驶场景分割表现。

[阅读原文](https://arxiv.org/abs/2611.06160)

## 内容

arXiv:2611.06160v1 Announce Type: new
Abstract: Existing reasoning segmentation frameworks typically employ multimodal large language models (MLLMs) with broad world knowledge to extract semantics in a human-like manner and generate corresponding segmentation masks. Nevertheless, these frameworks lack the necessary scene-specific awareness. This paper introduces driving scene reasoning segmentation (DSRS), a scene-specific task that requires models to interpret implicit instructions, infer spatial relations, detect potential risks, handle challenging conditions, and comprehend underlying traffic rules, ultimately generating accurate segmentation masks. Meanwhile, we establish a benchmark dataset to facilitate future research on the DSRS task. To pioneer this task, we propose DSRS-Net, a novel architecture with advanced reasoning segmentation capability for automated driving. Specifically, DSRS-Net seamlessly infuses geometric features for deeper reasoning segmentation, without compromising the original multimodal fusion mechanism. This strategy effectively mitigates the modality representation mismatch in MLLMs caused by RGB-only pretraining, while enhancing the integration of geometric, contextual, and linguistic features. Extensive experiments demonstrate the superior performance of DSRS-Net in both driving scene reasoning segmentation and other language-driven segmentation tasks across various public datasets. The source code and dataset will be released upon publication.
