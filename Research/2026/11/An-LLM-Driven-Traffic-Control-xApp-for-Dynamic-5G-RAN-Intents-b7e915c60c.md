---
title: "An LLM-Driven Traffic-Control xApp for Dynamic 5G RAN Intents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25736"
tags: ["xApp", "5G RAN", "LLM控制"]
---

# An LLM-Driven Traffic-Control xApp for Dynamic 5G RAN Intents

提出LLM驱动5G RAN流量控制xApp，动态适配意图，平均意图满足率0.91。

[阅读原文](https://arxiv.org/abs/2611.25736)

## 内容

arXiv:2611.25736v1 Announce Type: cross
Abstract: Programmable Radio Access Networks (RANs) enable runtime deployment of traffic-control functions, but selecting the appropriate configuration remains challenging as network conditions and service requirements change over time. Conventional solutions often rely on static rules or learning-based controllers with predefined state and action spaces, limiting their ability to accommodate changing intents. This paper introduces an LLM-driven xApp for traffic control in programmable RANs. The proposed architecture combines operator-defined service intents, runtime E2 interface telemetry, and the currently deployed configuration to generate traffic-management policies without blocking packet forwarding or the processing of incoming E2 measurements during LLM inference. Experiments on an OpenAirInterface 5G environment show that the proposed controller dynamically adapts the traffic-control pipeline to runtime intent changes, achieving an average intent satisfaction ratio of 0.91, compared with 0.52 for a static TC-RAN configuration. When channel conditions degrade, the controller maintains an intent satisfaction ratio of approx. 0.88, compared with approx. 0.4 for the static baseline.
