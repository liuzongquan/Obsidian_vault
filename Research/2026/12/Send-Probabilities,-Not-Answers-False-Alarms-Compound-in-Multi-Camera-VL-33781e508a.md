---
title: "Send Probabilities, Not Answers: False Alarms Compound in Multi-Camera VLM Agent Teams"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38272"
tags: ["CaPS", "多摄像头", "VLM智能体"]
---

# Send Probabilities, Not Answers: False Alarms Compound in Multi-Camera VLM Agent Teams

指出VLM多摄像头智能体传答案会累积误报，提出共享校准概率CaPS，32摄像头下平衡准确率96.6%。

[阅读原文](https://arxiv.org/abs/2611.38272)

## 内容

arXiv:2611.38272v1 Announce Type: new
Abstract: In multi-view scene understanding, multi-agent systems built on vision-language models (VLMs) mostly exchange answers or text reports, and what their agents should communicate as cameras are added remains largely unexamined. We show that with such messages, false alarms compound with every added camera, since any agent's mistaken yes can mislead the team. In rendered rooms, a team that trusts any yes falls from 79.9% to 46.6% accuracy on absent objects between 4 and 32 cameras; a stricter prompt, debate, a verifier or an aggregator does not stop the fall. The same model given all views in one prompt, a joint call, shows no such fall. A yes/no answer is the agent's probability cut at one half, so the margin between a confident and a marginal yes is gone before the team sees it. Following distributed detection theory, we propose Calibrated Probability Sharing (CaPS), in which each agent sends its probability of yes and the team fuses these probabilities with a threshold fitted for its own size, on labelled scenes or, without labels, on a joint call's answers. In the rooms, a CaPS team of 32 cameras reaches 96.6% balanced accuracy and 98.9% accuracy on absent objects, and on object existence across the rooms, ScanNet scans, Argoverse 2 driving scenes and the public 3D-POPE benchmark, pooled over camera counts, CaPS comes within 1.2 points of the joint call for five VLMs and surpasses it for a sixth.
