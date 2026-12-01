---
title: "GUIOpsBench: Evaluating Multimodal Agents on GUI-Centric Cloud Operations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38462"
tags: ["GUIOpsBench", "云运维", "GUI智能体"]
---

# GUIOpsBench: Evaluating Multimodal Agents on GUI-Centric Cloud Operations

发布21,680样本的云管理控制台GUI基准，七模型最佳定位准确率19.09%、纯截图任务成功率13.7%。

[阅读原文](https://arxiv.org/abs/2611.38462)

## 内容

arXiv:2611.38462v1 Announce Type: cross
Abstract: Routine cloud administration requires operators to interpret visual dashboards, navigate dense interfaces, and follow procedural instructions across multiple console pages. These workflows are not directly assessed by telemetry-centered AIOps benchmarks or general-purpose GUI-agent benchmarks. Motivated by an industrial study of routine operations, we introduce GUIOpsBench, a benchmark for evaluating vision-language models on cloud management consoles. GUIOpsBench contains 21,680 annotated samples from AWS, Google Cloud, Alibaba Cloud, and Volcengine, organized into Ops-UI Understanding, Ops-Action Grounding, and Ops-Task Completion. A dual-path collection engine combines SOP-guided trajectory generation with exploration-driven semantic reconstruction to capture both documented procedures and a broader range of interface states. Evaluations of seven proprietary and open-source models reveal substantial limitations in domain-specific understanding and precise visual interaction. The best average grounding accuracy is 19.09%, and the highest average task success rate using screenshots alone is 13.7%. With DOM-assisted grounding and multi-agent execution in TrajMAS, the highest average task success rate rises to 50.1%, while substantial room for improvement remains. These results identify visual grounding and operational knowledge as key challenges for reliable GUI-based cloud automation.
