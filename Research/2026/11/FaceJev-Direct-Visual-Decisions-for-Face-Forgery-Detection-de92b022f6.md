---
title: "FaceJev: Direct Visual Decisions for Face Forgery Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21604"
tags: ["FaceJev", "人脸伪造检测", "MLLM"]
---

# FaceJev: Direct Visual Decisions for Face Forgery Detection

让MLLM对八个面部部件独立作答并从答案logits读异常概率，配合16万图数据集与FS-GRPO，未见操纵上领先7.25点。

[阅读原文](https://arxiv.org/abs/2611.21604)

## 内容

arXiv:2611.21604v1 Announce Type: new
Abstract: Face forgery detection methods often perform well on seen manipulations but generalize poorly to unseen ones. Multimodal Large Language Models (MLLMs) can recognize facial parts and assess their visual plausibility. Existing MLLM-based methods typically express these judgments through textual explanations, but seldom treat individual part decisions as explicit learning targets. We present FaceJev, an MLLM-based method for face forgery detection through direct visual decisions. Following the Jev formulation, FaceJev answers eight independent questions about facial parts using a shared image encoding and reads anomaly probabilities from the native answer logits. A face is classified as forged if any part is predicted to be abnormal, directly linking the detection result to the part decisions. We construct PartForensics, a dataset of approximately 160k images with binary anomaly targets for the eight facial parts, to supervise these decisions. We further propose FS-GRPO, which optimizes each part decision through an exact reward comparison with its alternative, using both detection and part rewards. FaceJev outperforms the strongest baseline by 7.25 percentage points on unseen manipulations. Extensive ablation studies validate our design choices and the effectiveness of the main components.
