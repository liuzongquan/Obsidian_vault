---
title: "完整提示词：\n\n我希望你通过我自己的 Anthropic API 账号，使用 Claude 模型完成指定任务：[例如撰写播客嘉宾准备资料]。\n\n通过安全的密钥输入框向我索取 Anthropic API..."
source: "AI Will(@FinanceYF5)"
category: "人工智能"
score: 62
published: "2026-11-19T09:16:56+08:00"
link: "https://x.com/FinanceYF5/status/2123223969746608496"
tags: ["Anthropic API", "Claude", "提示词"]
---

# 完整提示词：

我希望你通过我自己的 Anthropic API 账号，使用 Claude 模型完成指定任务：[例如撰写播客嘉宾准备资料]。

通过安全的密钥输入框向我索取 Anthropic API...

分享一段完整提示词，让 Agent 通过自有 Anthropic API Key 调用 Claude 并保存配置。

[阅读原文](https://x.com/FinanceYF5/status/2123223969746608496)

## 内容

完整提示词：  
  
我希望你通过我自己的 Anthropic API 账号，使用 Claude 模型完成指定任务：[例如撰写播客嘉宾准备资料]。  
  
通过安全的密钥输入框向我索取 Anthropic API Key，绝不要在聊天中输入或显示。如果 API Key 属于特定 Anthropic Workspace，也通过相同的安全方式索取 Workspace ID。  
  
只在你的计算机上保存 API Key，绝不打印或暴露。编写一个调用 Anthropic Messages API 的辅助脚本。  
  
API 地址：  
[api.anthropic.com/v1/messages](https://api.anthropic.com/v1/messages)  
请求时使用 x-api-key 和 anthropic-version 请求头。如果我提供了 Workspace ID，还需要添加 anthropic-workspace-id 请求头。  
  
查询我的 API Key 可以使用哪些模型。  
  
通过 GET /v1/models 获取可用模型列表，并展示给我，让我选择需要使用的模型。  
  
发送一条简短的测试消息，确认 API 调用正常。  
  
如果调用失败，告诉我具体错误，例如 API 余额不足，以便我前往 Anthropic 控制台处理账单问题。  
  
控制台：  
[console.anthropic.com](https://console.anthropic.com)  
  
测试成功后，更新你的 Skill 和所有相关日常任务流程。  
让指定的 [模型] 负责生成初稿，再由你负责审核和事实核查。  
  
注意，部分模型会在正式文本前返回 thinking 内容，只保留 text 类型的内容块。  
  
如果 API 调用失败，就由你自行完成初稿，并告诉我失败原因。  
  
将这套配置保存到你的长期记忆或持久配置中，确保以后执行类似任务时能够继续使用，不需要每次重新设置。  
[x.com/lennysan/statu…](https://x.com/lennysan/status/2122493471982592455)

![Lenny Rachitsky](https://pbs.twimg.com/profile_images/1592990461517389824/iln8hi1f_normal.jpg)

Lenny Rachitsky@lennysan

Here's the prompt:  
  
I want you to use Anthropic's Claude models through my own Anthropic API account for [task, e.g. drafting my podcast guest briefs].  
  
1. Ask me for my Anthropic API key with a secure secret field (never in chat). If my key belongs to a specific Anthropic workspace, ask for that workspace ID the same way.  
2. Store it only on your computer and never print it. Write a small helper script that calls the Anthropic Messages API ([api.anthropic.com/v1/messages](https://api.anthropic.com/v1/messages)) with the x-api-key and anthropic-version headers, plus the anthropic-workspace-id header if I gave you one.  
3. List the models my key can use (GET /v1/models) and show them to me so I can pick one.  
4. Send a short test message and confirm it works. If it fails, tell me the exact error (e.g. credit balance too low) so I can fix billing at [console.anthropic.com](http://console.anthropic.com).  
5. Once it works, update your skill and any routines so [model] writes the first draft and you review and fact-check it. Some models return a thinking block before the text, so keep only the text blocks. If a call fails, fall back to drafting yourself and tell me why.  
6. Save this setup to your memory so it sticks.

[🔗 View Quoted Tweet](https://x.com/lennysan/status/2122493471982592455)

💬0🔄0❤️0👀248
