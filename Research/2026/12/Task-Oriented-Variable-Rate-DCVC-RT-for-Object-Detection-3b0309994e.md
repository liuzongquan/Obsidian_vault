---
title: "Task-Oriented Variable-Rate DCVC-RT for Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04981"
tags: ["神经视频编码", "目标检测", "DCVC-RT"]
---

# Task-Oriented Variable-Rate DCVC-RT for Object Detection

将DCVC-RT按检测特征监督改造，mAP BD-rate相对HEVC达-62.7%，且不改变推理拓扑。

[阅读原文](https://arxiv.org/abs/2612.04981)

## 内容

arXiv:2612.04981v1 Announce Type: new
Abstract: Practical neural video codecs primarily optimize reconstruction fidelity, whereas machine-centric analytics require rate-efficient preservation of task-relevant information. This paper adapts DCVC-RT, a practical single-model variable-rate neural video codec, for object detection by reformulating its P-frame optimization under detector-feature supervision. We jointly adapt the inter-frame DMC and a cloned YOLOv5s frontend using a quality-conditioned rate-task objective, while keeping the intra-frame codec and teacher branch frozen; the detector backend is not involved in fine-tuning. The proposed adaptation retains DCVC-RT's recurrent coding structure and module-bank-based rate control, requires no detection annotations during codec fine-tuning, and introduces no additional semantic bitstream. On eight SFU-HW-Objects-v1 Class-C and Class-D sequences, using actual coded-stream rates, DCVC-RT-VCM achieves average HEVC-anchored BD-rates of -62.7%/-64.6% for mAP@0.5/mAP@[0.5:0.95], compared with -54.9%/-58.1% for pretrained DCVC-RT. At matched bitrates, it also achieves the highest detection accuracy among actual-bitstream methods at four of six evaluated rates, while codec-only throughput remains essentially unchanged. These results demonstrate that task-oriented adaptation can shift a practical variable-rate neural codec toward more favorable rate-detection operating points without altering its inference topology.
