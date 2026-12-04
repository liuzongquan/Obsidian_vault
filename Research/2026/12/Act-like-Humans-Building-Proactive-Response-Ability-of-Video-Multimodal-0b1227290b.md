---
title: "Act like Humans: Building Proactive Response Ability of Video Multimodal Large Language Models via Training-free Information Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05289"
tags: ["CIAct", "主动响应", "流式视频问答"]
---

# Act like Humans: Building Proactive Response Ability of Video Multimodal Large Language Models via Training-free Information Estimation

提出免训练CIAct以累积信息估计决定视频MLLM何时作答，在OVO-Bench提升4.04%，并让LLaVA-OneVision省27%观看时间。

[阅读原文](https://arxiv.org/abs/2612.05289)

## 内容

arXiv:2612.05289v1 Announce Type: cross
Abstract: How to make multimodal large language models (MLLMs) act like humans in online video interaction remains a daunting challenge, primarily due to their lack of proactive response capability. In this paper, we propose a novel and plug-and-play approach for MLLMs, termed Cumulative Information based Active response (CIAct). Motivated by human behaviors, CIAct formulates it as a problem of cumulative information estimation, i.e., allowing the MLLM to respond to questions when it feels that sufficient relevant information has been accumulated. This definition not only allows CIAct to leverage existing lightweight vision-language models to help perceive query-related information, but also avoids the expensive MLLM-based video watching and dedicated SFT tuning. Moreover, CIAct is also equipped with a carefully designed memory replay scheme, helping it to cope with different online QA tasks efficiently, such as backward tracing, real-time perception, and forward active responding. To validate CIAct, we apply it to two representative offline MLLMs and compare it with a set of proactive response models and methods on both online and offline benchmarks. The experimental results not only show that it outperforms existing methods on streaming benchmarks, e.g., +4.04% on OVO-Bench, but also confirm its great benefits for existing offline MLLMs. For instance, CIAct helps LLaVA-OneVision save about 27% of video-watching time on LVBench while obtaining a +1.3% performance gain.
