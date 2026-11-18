---
title: "How internal AI assistants leak data through permissions"
source: "Hugging Face Forums"
category: "英文社区"
score: 60
published: "2026-11-19T05:43:28+08:00"
link: "https://discuss.huggingface.co/t/how-internal-ai-assistants-leak-data-through-permissions/192110"
tags: ["权限越权", "RAG数据泄露", "访问控制"]
---

# How internal AI assistants leak data through permissions

论坛帖分析内部 AI 助手因使用管理员账号检索而越权泄露敏感数据，建议按请求用户权限过滤。

[阅读原文](https://discuss.huggingface.co/t/how-internal-ai-assistants-leak-data-through-permissions/192110)

## 内容

Many companies connect AI assistants to internal drives so employees can ask questions about policies and documents. A common risk is that the assistant can access more than the person asking should see.

**Example:** An HR assistant is connected to the HR folder to answer leave and benefits questions. The same folder contains compensation data. An employee asks about salary ranges, and the assistant answers using that file.

**Why it happens:** The assistant often runs with the permissions of the account that set it up, usually an admin. It does not know which documents are sensitive unless access is restricted at the data level.

**How teams prevent it:**

* Apply the requesting user’s permissions to every retrieval, not a shared service account
* Separate sensitive data into locations the assistant cannot reach
* Test with questions users should not get answers to, including indirect phrasing like “summarize” or “compare”
* Review retrieval logs for access to sensitive files

**Key point:** An AI assistant will use whatever data it can reach. Access control has to happen before the model, not inside the prompt.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/how-internal-ai-assistants-leak-data-through-permissions/192110)
