---
title: "吴恩达老师与 Rohit Prsad 的 DeepLearning AI 免费课程「Agent Harness Engineering」\n\n@DeepLearningAI 上线免费初级短课「Agent..."
source: "meng shao(@shao__meng)"
category: "技术工程"
score: 72
published: "2026-12-03T15:59:21+08:00"
link: "https://x.com/shao__meng/status/2128398670156673493"
tags: ["Agent Harness", "OpenWorker SDK", "护栏与记忆"]
---

# 吴恩达老师与 Rohit Prsad 的 DeepLearning AI 免费课程「Agent Harness Engineering」

@DeepLearningAI 上线免费初级短课「Agent...

博主详述该免费课结构：5段视频加代码实验，讲解Agent Harness定义，以及护栏、记忆、上下文压缩等要点，SDK以MIT协议开源。

[阅读原文](https://x.com/shao__meng/status/2128398670156673493)

## 内容

吴恩达老师与 Rohit Prsad 的 DeepLearning AI 免费课程「Agent Harness Engineering」  
  
[@DeepLearningAI](https://x.com/DeepLearningAI) 上线免费初级短课「Agent Harness Engineering: Build an agent by wrapping an LLM with a harness」，时长 1 小时 3 分钟，由 DeepLearning AI 创始人吴恩达老师讲授，和他共同打造开源 OpenWorker Harness SDK 的 Rohit Prsad 联合授课。  
  
[deeplearning.ai/courses/agent-…](https://www.deeplearning.ai/courses/agent-harness-engineering)  
  
# Agent Harness 是什么  
  
课程把 Agent Harness 定义为包在 LLM 外面的那层代码：由程序反复调用模型，让模型决定下一步是调用工具、执行动作还是向用户发消息。这套模式已广泛用于各类应用，从一种 Agent 切到另一种，主要改的是指令和工具。课上会对照 coding agent 和客服 Agent，再用 OpenWorker Harness SDK 贯穿一个具体案例：把杂乱的 Downloads 文件夹整理进子目录：先用一句提示词让 coding agent 搭出可运行版本，再逐步补上护栏和记忆，最后在 Practice Build 里独立完成完整版。  
  
吴恩达老师在 The Batch 中也补充过，长时运行的 Agent 往往要处理记忆与上下文压缩、护栏、审批、凭证隔离和沙箱。他们原本是为改进 OpenWorker Desktop 做的这套 SDK，后来发现能通用到其他 Agent，便以 MIT 协议开源，且不绑定特定模型厂商。  
  
# 课程怎么安排  
  
全课为单一模块，包含 5 段视频、1 个代码实验，以及 1 项需 Pro 的计分测验，另附可选术语表：  
  
1. Build an Agent by Wrapping an LLM with a Harness（视频，8 分钟）：拆解整理 Downloads 的请求、响应与工具调用循环。  
  
2. Why Agent Harness Engineering（视频，8 分钟）：对比不同 Agent，看它们如何主要在指令和工具上分叉。  
  
3. Agent Safety: Implementing Guardrails（视频，8 分钟）：拦截敏感文件读取、在内容进入 LLM 前脱敏 API key、移动机密文件前先征求用户批准。  
  
4. Agent Memory（视频，5 分钟）：让 Agent 询问一次整理偏好并在后续运行中复用，同时介绍其他记忆架构与上下文压缩。  
  
5. Practice Build with Andrew（视频 13 分钟 + 代码实验 10 分钟）：官方称为新型交互实验，引导会给提示、答疑并检查进度，你一边向 coding agent 发提示，一边把完整的文件整理 Agent 做出来。  
  
其后是 Review Questions 计分测验（需 Pro）和可选 Glossary。课上会安装 OpenWorker Skill，通过一句提示词让 coding agent 搭建整理器，因此官方注明不必手写代码，适合此前没做过 Harness、想通过动手建立直觉的开发者。

![Tweet Image](https://pbs.twimg.com/media/HYmXTVjbAAApmwR.jpg)

![DeepLearning.AI](https://pbs.twimg.com/profile_images/2099541018089607169/6_ec0Cx__normal.jpg)

DeepLearning.AI@DeepLearningAI

Build an agent by wrapping an LLM with a harness.   
  
In Agent Harness Engineering, taught by [@AndrewYNg](https://x.com/AndrewYNg) and Rohit Prsad ([@rohitcprasad](https://x.com/rohitcprasad)), you'll use a coding agent and the OpenWorker Harness SDK to build a file-organizing agent with guardrails and memory.   
  
Enroll for free: [bit.ly/4kSsc8h](https://bit.ly/4kSsc8h)

![Tweet Image](https://pbs.twimg.com/media/HYjJpJKWEAASDum.jpg)

[🔗 View Quoted Tweet](https://x.com/DeepLearningAI/status/2128184256602214690)

💬1🔄1❤️5👀386📊2
