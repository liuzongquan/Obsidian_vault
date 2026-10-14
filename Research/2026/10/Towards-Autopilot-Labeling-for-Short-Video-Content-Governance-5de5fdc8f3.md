---
title: "Towards Autopilot Labeling for Short Video Content Governance"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15687"
tags: ["短视频治理", "自动标注", "多模态LLM"]
---

# Towards Autopilot Labeling for Short Video Content Governance

提出多阶段自动驾驶标注框架用于短视频内容治理，实网人工成本降低最多85%。

[阅读原文](https://arxiv.org/abs/2610.15687)

## 内容

arXiv:2610.15687v1 Announce Type: new
Abstract: The explosive growth of short videos has presented significant challenges to content governance. Traditional manual labeling is inefficient, slow to iterate, and costly. Therefore, we explore and develop a multi-stage autopilot labeling framework aimed at progressively increasing the level of automation in short video content annotation. To move beyond the heavy reliance on human expert labeling at the initial L0 stage, we first introduce a discriminative MLLM labeler at the L1 stage, which is fine-tuned with supervised data to directly predict labels for short videos. Advancing to the L2 stage, we shift to a domain-adaptive MLLM pretrained on short video data and use it for zero-shot labeling, enabling flexible generalization without task-specific supervision. In the L3 stage, we propose an agentic annotation workflow, and equip the agent with several key tools, which empower the agent to handle complex, unfamiliar, or vaguely defined cases, significantly reducing the need for human intervention. We conduct extensive experiments across various content issues, and results demonstrate that each stage of the autopilot labeling framework progressively improves labeling accuracy, and has significantly reduced manual labor costs in real-world applications by up to 85%.
