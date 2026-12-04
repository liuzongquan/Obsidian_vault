---
title: "Adapting SAM2 for Video Amodal Segmentation with Self-Guided Temporal Propagation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04970"
tags: ["SAM2", "视频非模态分割", "自提示传播"]
---

# Adapting SAM2 for Video Amodal Segmentation with Self-Guided Temporal Propagation

SAMVAS基于SAM2引入可见性引导记忆选择与自提示传播，仅用初始提示即可完成视频非模态分割。

[阅读原文](https://arxiv.org/abs/2612.04970)

## 内容

arXiv:2612.04970v1 Announce Type: new
Abstract: Video amodal segmentation (VAS) predicts the complete shape of a target object, including occluded regions. This task is inherently challenging because amodal perception is ill-posed with multiple plausible solutions and under-constrained when observable cues are limited. Existing methods often rely on frame-wise additional inputs to supplement insufficient visual evidence. However, these requirements limit practicality by tying the model's inference process to these auxiliary inputs. In this paper, we propose SAMVAS, a SAM2-based VAS framework. By leveraging its tracking-based design, our method maintains the target across frames using only an initial prompt. To adapt SAM2 to amodal segmentation, we further introduce visibility-guided memory selection and self-prompt propagation strategies. By filtering unreliable memory features and adaptively updating target locations, our framework achieves self-guided temporal propagation across complex changes in position and shape. We evaluate SAMVAS on synthetic and real-world VAS datasets. Experimental results show that our approach consistently outperforms existing methods and demonstrates the effectiveness of adapting SAM2 to amodal perception.
