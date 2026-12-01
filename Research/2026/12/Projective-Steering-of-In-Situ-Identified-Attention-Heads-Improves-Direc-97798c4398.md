---
title: "Projective Steering of In Situ-Identified Attention Heads Improves Directional Relation Prediction in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38708"
tags: ["投影引导", "方向关系", "注意力头"]
---

# Projective Steering of In Situ-Identified Attention Heads Improves Directional Relation Prediction in Vision-Language Models

用激活修补定位因果注意力头并做投影引导，VLM方向关系任务准确率最多提升7.9点且不损通用能力。

[阅读原文](https://arxiv.org/abs/2611.38708)

## 内容

arXiv:2611.38708v1 Announce Type: new
Abstract: Despite their strong general capabilities, vision-language models (VLMs) struggle to accurately predict directional relations such as left of, right of, above, below, in front of, and behind. Steering offers a lightweight way to improve model behavior at inference time without expensive weight optimization by shifting internal activations of selected model components (e.g., attention heads). Its effectiveness depends on finding suitable components that influence the desired behavior. Therefore, probing is commonly used to identify steering targets. However, this probing-steering pipeline has two weaknesses. First, probing establishes correlation, not causation: a concept being decodable from a representation does not necessarily influence the final answer. Second, most steering methods add a fixed vector to the activations regardless of the input, which can degrade output quality through over- or under-steering. In this paper, we are the first to leverage activation patching to reliably identify causally important attention heads to steer, and we propose projective steering, which amplifies a head's mean-centered activation along a spatially discriminative direction. By combining activation patching with a faithfulness analysis, we find that 1% of the attention heads in the language model decoder drive directional relation prediction. Steering these heads improves accuracy on directional relation tasks by 1.4, 6.5, and 7.9 percentage points on average for InternVL3.5, Ministral3, and Gemma3, respectively, without degrading general visual question answering performance. Our projective steering outperforms all evaluated state-of-the-art inference-time methods designed for spatial tasks. Thus, it offers a minimally invasive, training-free, yet effective approach to mitigate directional relation failures in VLMs.
