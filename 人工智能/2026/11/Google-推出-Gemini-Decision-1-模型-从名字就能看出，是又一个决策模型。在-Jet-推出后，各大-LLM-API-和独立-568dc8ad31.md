---
title: "Google 推出 Gemini Decision 1 模型\n\n从名字就能看出，是又一个决策模型。在 Jet 推出后，各大 LLM API 和独立 LLM 模型团队都推出了自己的 Jet，这对 Goo..."
source: "meng shao(@shao__meng)"
category: "人工智能"
score: 85
published: "2026-11-12T08:13:18+08:00"
link: "https://x.com/shao__meng/status/2120671238570045609"
tags: ["Gemini Decision 1", "Decisions API", "0输出token"]
---

# Google 推出 Gemini Decision 1 模型

从名字就能看出，是又一个决策模型。在 Jet 推出后，各大 LLM API 和独立 LLM 模型团队都推出了自己的 Jet，这对 Goo...

KOL转述Google发布Gemini Decision 1决策模型：单次推理批量打分上千问题、输出token为0、每百万输入token 0.1美元、256K上下文。

[阅读原文](https://x.com/shao__meng/status/2120671238570045609)

## 内容

Google 推出 Gemini Decision 1 模型  
  
从名字就能看出，是又一个决策模型。在 Jet 推出后，各大 LLM API 和独立 LLM 模型团队都推出了自己的 Jet，这对 Google 确实也是很有必要的组合部分。如果你正在使用 Google AI Studio API，可以看：  
[aistudio.google.com/docs/decisions…](https://aistudio.google.com/docs/decisions-api)   
  
Decisions API 使用模型 gemini-decision-1，把同一份输入和最多 1,000 道彼此独立的问题一起送进去，在一次推理中完成打分，返回校准后的概率和置信度，不生成任何文本，输出 token 恒为 0。  
  
问题只有三类：判断是或否（给出「是」的概率）、在固定选项中选一个、按有顺序的等级打分。程序用这些数字去做路由、过滤，或决定是否交给人工处理，而不是等待一段解释。如果需要摘要、理由或自定义 JSON，文档明确建议改用普通生成接口。  
  
每 1M 输入 token 0.10 美元，不另收输出费；同一份共享输入只计一次，各问题只追加自己的说明。免费档输入免费，但官方配额为每分钟 200 次请求、5 万 token，每天 1 万次；免费档内容会用于改进产品，付费档不会。

![Tweet Image](https://pbs.twimg.com/media/HW4jPdsacAABRN_.jpg)

![Logan Kilpatrick](https://pbs.twimg.com/profile_images/1943787288955084800/QOl7OJMc_normal.jpg)

Logan Kilpatrick@OfficialLoganK

Introducing Gemini Decision 1, our new frontier decision model in the Gemini API.  
  
It is $0.10 per 1M input tokens with no additional cost. With support for image, audio, video, and PDF natively, 256K context window, & 1K questions.  
  
You can try it for free in the API!

![Tweet Image](https://pbs.twimg.com/media/HW3Mvh9aoAAmICR.jpg)

[🔗 View Quoted Tweet](https://x.com/OfficialLoganK/status/2120581433639198885)

💬4🔄0❤️4👀422📊4
