---
title: "Agents are sessions, not requests: size GKE node pools for AI agent sessions"
source: "Google Developers Blog"
category: "技术工程"
score: 74
published: ""
link: "https://developers.googleblog.com/agents-are-sessions-not-requests-size-gke-node-pools-for-ai-agent-sessions/"
tags: ["GKE", "Agent Substrate", "成本降40%"]
---

# Agents are sessions, not requests: size GKE node pools for AI agent sessions

谷歌提出智能体会话宜按会话而非请求分配资源，借助 Agent Substrate 与 AX 可将闲置会话转储，节点成本最多降 40%。

[阅读原文](https://developers.googleblog.com/agents-are-sessions-not-requests-size-gke-node-pools-for-ai-agent-sessions/)

## 内容

AI agent sessions remain active and idle for most of the workday, making traditional one-Pod-per-session allocations inefficient for cluster resources. By using open-source tools like Agent Substrate and AX on GKE, developers can park idle sessions in object storage to release compute resources while maintaining session state. This approach optimizes resource utilization and reduces Kubernetes node costs by up to 40%.
