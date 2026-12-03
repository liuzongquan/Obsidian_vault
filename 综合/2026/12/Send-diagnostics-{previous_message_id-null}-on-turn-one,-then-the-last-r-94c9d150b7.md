---
title: "Send diagnostics: {previous_message_id: null} on turn one, then the last response id on every turn a..."
source: "Ado(@adocomplete)"
category: "综合"
score: 65
published: "2026-12-03T08:13:36+08:00"
link: "https://x.com/adocomplete/status/2128281462264983647"
tags: ["缓存诊断", "previous_message_id", "API"]
---

# Send diagnostics: {previous_message_id: null} on turn one, then the last response id on every turn a...

介绍缓存诊断用法：逐轮传上一条响应 id，返回 model_changed 等具体未命中原因。

[阅读原文](https://x.com/adocomplete/status/2128281462264983647)

## 内容

Send diagnostics: {previous\_message\_id: null} on turn one, then the last response id on every turn after. The API keeps a fingerprint (hashes and token estimates, never your prompt) and diffs it.  
  
You get one of: model\_changed, system\_changed, tools\_changed, messages\_changed, plus roughly how many tokens fell after the break.  
  
No beta header needed.

💬1🔄0❤️0👀498📊1
