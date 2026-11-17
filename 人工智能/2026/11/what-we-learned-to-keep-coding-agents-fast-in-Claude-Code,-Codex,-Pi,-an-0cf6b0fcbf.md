---
title: "what we learned to keep coding agents fast in Claude Code, Codex, Pi, and more: \n\n– a single timesta..."
source: "ollama(@ollama)"
category: "人工智能"
score: 76
published: "2026-11-17T11:27:09+08:00"
link: "https://x.com/ollama/status/2122531964154712541"
tags: ["前缀缓存", "Together AI", "Coding Agent"]
---

# what we learned to keep coding agents fast in Claude Code, Codex, Pi, and more: 

– a single timesta...

Ollama 与 Together 总结让编码 Agent 保持高速的缓存要点：系统提示中的时间戳、推理强度变更会破坏缓存。

[阅读原文](https://x.com/ollama/status/2122531964154712541)

## 内容

what we learned to keep coding agents fast in Claude Code, Codex, Pi, and more:   
  
– a single timestamp in the system prompt can break the cache  
– changing reasoning effort can wipe the whole cache  
– telling the agent its output was cut off will get it to read what it missed

![Together AI](https://pbs.twimg.com/profile_images/2028879663221882886/sMzEKnKc_normal.jpg)

Together AI@togethercompute

coding agents resend the whole conversation on every turn. prefix caching keeps long sessions fast, but only if the harness and the inference engine both do their part.  
  
[@zainhas](https://x.com/zainhas) from Together and [@parthsareen](https://x.com/parthsareen) from [@ollama](https://x.com/ollama) wrote down what each side needs to get right.   
  
[together.ai/blog/making-op…](https://www.together.ai/blog/making-open-models-work-for-long-horizon-agentic-workloads)

[🔗 View Quoted Tweet](https://x.com/togethercompute/status/2122490284768624778)

💬19🔄4❤️44👀3882📊18
