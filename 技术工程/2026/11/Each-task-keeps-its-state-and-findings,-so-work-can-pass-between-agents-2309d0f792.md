---
title: "Each task keeps its state and findings, so work can pass between agents and engineers and resume aft..."
source: "OpenAI Developers(@OpenAIDevs)"
category: "技术工程"
score: 77
published: "2026-11-20T01:42:04+08:00"
link: "https://x.com/OpenAIDevs/status/2123471884876427328"
tags: ["Codex", "任务状态传递", "调度循环"]
---

# Each task keeps its state and findings, so work can pass between agents and engineers and resume aft...

OpenAI介绍其任务服务如何按状态调度Codex Agent并跨评审、部署环节续跑。

[阅读原文](https://x.com/OpenAIDevs/status/2123471884876427328)

## 内容

Each task keeps its state and findings, so work can pass between agents and engineers and resume after a code review or deployment.  
  
Engineers define the workflow in the task service. A dispatch loop periodically checks which tasks are ready for the next step. It assigns an agent to each task by starting a Codex turn with the instructions for the task’s current state.  
  
For example, a task waiting on a pull request review can subscribe to review comments. The agent doesn’t need to keep running while an engineer reviews the fix. When a matching comment arrives, the task becomes ready again and the dispatch loop can assign an agent to address the feedback.  
  
After deployment, another agent picks up the same task to check whether performance has returned to baseline.

![Tweet Image](https://pbs.twimg.com/media/HXgVqubWcAAuYe3.png)

💬1🔄1❤️15👀2290📊3
