---
title: "Proactive Memory for Event-Driven LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36967"
tags: ["ProactMem", "主动记忆", "事件流"]
---

# Proactive Memory for Event-Driven LLM Agents

提出将历史组织为近期事件、时间轨迹与行为规律并回放校验的主动记忆，F1达52.6%，相对提升21.4%。

[阅读原文](https://arxiv.org/abs/2610.36967)

## 内容

arXiv:2610.36967v1 Announce Type: new
Abstract: Proactive LLM agents anticipate service opportunities from ongoing observations and accumulated history. Existing approaches emphasize recent context or retrieval of related memories, providing limited support for validating recurring behavioral regularities and assessing their applicability to the current event. We propose Proactive Memory (ProactMem), which organizes history into recent events, temporal trajectories, and behavioral regularities. Trajectory facts are checked against source events, and regularities are assessed through historical replay before being matched to current conditions. We also construct ProactiveStream, a longitudinal benchmark covering three application scopes, where agents process isolated event streams chronologically under episode-aware opportunity labels. On ProactiveStream, ProactMem achieves an overall effectiveness (F1) of 52.6%, a 21.4% relative improvement over the strongest of five external baselines. Code is available at: https://anonymous.4open.science/r/ProactMem-5351/.
