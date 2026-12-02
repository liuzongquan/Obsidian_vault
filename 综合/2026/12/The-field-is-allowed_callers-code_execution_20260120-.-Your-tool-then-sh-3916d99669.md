---
title: "The field is allowed_callers: [\"code_execution_20260120\"]. Your tool then shows up inside the code e..."
source: "Ado(@adocomplete)"
category: "综合"
score: 75
published: "2026-12-02T06:57:17+08:00"
link: "https://x.com/adocomplete/status/2127899866139643957"
tags: ["Claude", "tool calling", "code exec"]
---

# The field is allowed_callers: ["code_execution_20260120"]. Your tool then shows up inside the code e...

介绍Claude编程式工具调用，加allowed_callers字段让工具在代码容器中异步调用。

[阅读原文](https://x.com/adocomplete/status/2127899866139643957)

## 内容

The field is allowed\_callers: ["code\_execution\_20260120"]. Your tool then shows up inside the code execution container as an async Python function, so Claude can loop, branch and asyncio.gather over it.  
  
Each call pauses the script and hands you a normal tool\_use block. You return the result to the running code, not to the model. Claude reads what the script prints.  
  
Non-obvious: send the container id back on every continuation, and describe your output shape in the tool description.

💬2🔄0❤️0👀1204📊2
