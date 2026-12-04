---
title: "Beyond the Current Prediction: Tracking Decoding Trajectories for Object Hallucination Detection in LVLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04714"
tags: ["HART", "幻觉检测", "解码不确定性"]
---

# Beyond the Current Prediction: Tracking Decoding Trajectories for Object Hallucination Detection in LVLMs

提出免训练的历史感知风险跟踪HART，用当前与历史累积token不确定度检测LVLM物体幻觉，优于仅看当前步的方法。

[阅读原文](https://arxiv.org/abs/2612.04714)

## 内容

arXiv:2612.04714v1 Announce Type: cross
Abstract: Large vision-language models (LVLMs) can confidently generate objects that are plausible under the generated context but absent from the image. Since LVLMs generate text token by token, the text that has already been generated can affect which object appears next. A hallucinated object can therefore follow naturally from the preceding text, even though no such object appears in the image. Existing object hallucination detectors use different signals, but they compute these signals only when the object is generated. However, the model may have generated the preceding text with high confidence, or it may have picked one of several plausible options. Later decoding only sees the generated tokens themselves, so the earlier hesitation of the model is no longer visible. In this paper, we propose History-Aware Risk Tracking (HART), a simple training-free method that tracks the prediction uncertainty throughout generation for object hallucination detection. We use the negative log-likelihood of each generated token as a measure of prediction uncertainty. HART scores each generated object with the uncertainty of its current prediction and the uncertainty accumulated over the preceding steps. It operates directly on token probabilities and requires no additional training, auxiliary generation, or internal model representations. Experiments across multiple LVLMs on MSCOCO, Pascal VOC, and Objects365 show that incorporating the decoding history improves over current-step scoring and achieves strong performance compared with existing training-free methods.
