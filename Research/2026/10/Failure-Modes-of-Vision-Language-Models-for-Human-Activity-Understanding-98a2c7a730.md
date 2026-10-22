---
title: "Failure Modes of Vision-Language Models for Human Activity Understanding in Thermal HRI"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29244"
tags: ["热成像", "VLM失效模式", "人机交互"]
---

# Failure Modes of Vision-Language Models for Human Activity Understanding in Thermal HRI

评估7个本地部署VLM在热成像人体活动理解上的失效模式，发现细粒度动作识别与时间线重建明显不足。

[阅读原文](https://arxiv.org/abs/2610.29244)

## 内容

arXiv:2610.29244v1 Announce Type: new
Abstract: Thermal cameras enable robots to perceive human activities in darkness while revealing less personally identifiable appearance information and fewer details of the surrounding environment than RGB cameras. As vision-language models (VLMs), originally developed for RGB imagery, are increasingly integrated into embodied systems for scene understanding and high-level planning, thermal sensing offers a promising way to extend activity perception to low-light and privacy-sensitive settings. However, the failure modes of VLMs in thermal human activity understanding for human-robot interaction (HRI) remain underexplored. We fill this gap by evaluating seven locally deployable VLMs, including models developed for physical AI and robotics, on two person-centric thermal datasets. Our diagnostic tasks examine fine-grained action recognition, activity timeline reconstruction, and the ability to withhold unsupported answers. Paired RGB recordings serve as a performance reference, while controlled variations in frame sampling, thermal input presentation, and reasoning are used to assess whether the observed errors can be mitigated. Our results show that models can recognize broad activity categories but struggle with fine-grained actions such as coughing, sneezing, and yawning. They also produce inaccurate event timelines and hallucinate actions involving objects. Simple thermal input preprocessing and additional reasoning offer only limited, model-dependent gains. Abstention behavior also varies across models even under explicit instructions, limiting their reliability for practical robotic use.
