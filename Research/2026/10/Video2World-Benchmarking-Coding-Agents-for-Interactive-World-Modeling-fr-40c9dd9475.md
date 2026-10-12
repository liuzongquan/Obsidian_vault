---
title: "Video2World: Benchmarking Coding Agents for Interactive World Modeling from Embodied Videos"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.04432"
tags: ["Video2World", "编码智能体", "世界模型"]
---

# Video2World: Benchmarking Coding Agents for Interactive World Modeling from Embodied Videos

提出Video2World基准，评估编码智能体从具身视频自动构建交互仿真，Claude Opus 5使任务成功率从5%升至15%以上。

[阅读原文](https://arxiv.org/abs/2610.04432)

## 内容

arXiv:2610.04432v3 Announce Type: replace-cross
Abstract: Building interactive simulators from real-world observations is a promising way to scale embodied data, but current pipelines still rely heavily on manual environment construction and calibration. We study whether frontier foundation models and coding agents can automate this process end to end. We formulate \emph{autonomous video-to-simulation} as a software engineering task in which an agent observes an embodied video, constructs the corresponding simulated environment and robot behavior, and iteratively refines the result through execution feedback. To evaluate this capability, we introduce \textbf{Video2World}, a benchmark comprising 222 reconstruction instances derived from 189 robot and human demonstration videos. Video2World measures reconstructed worlds along geometric fidelity, dynamic fidelity, and functional correctness, capturing spatial perception, physical reasoning, and executable interaction. Evaluating 9 frontier coding-agent systems reveals a sharp improvement in Task success beginning with Claude Opus 5, rising from below 5\% to over 15\%, while substantial gaps to human-assisted reconstruction remain. We further find that worlds that look better could work worse: better visual fidelity does not always lead to higher task success. This echoes the broader gap between perceptual realism and factual correctness observed in generative models.
