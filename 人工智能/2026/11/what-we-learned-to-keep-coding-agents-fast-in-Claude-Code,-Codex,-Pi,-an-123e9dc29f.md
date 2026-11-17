---
title: "what we learned to keep coding agents fast in Claude Code, Codex, Pi, and more: \n\n– a single timesta..."
source: "ollama(@ollama)"
category: "人工智能"
score: 80
published: "2026-11-17T11:16:26+08:00"
link: "https://x.com/ollama/status/2122529267859014006"
tags: ["prefix caching", "coding agent", "Claude Code"]
---

# what we learned to keep coding agents fast in Claude Code, Codex, Pi, and more: 

– a single timesta...

Ollama与Together AI总结编码Agent提速要点：系统提示中的时间戳、调整推理强度会破坏前缀缓存。

[阅读原文](https://x.com/ollama/status/2122529267859014006)

## 内容

what we learned to keep coding agents fast in Claude Code, Codex, Pi, and more:   
  
– a single timestamp in the system prompt can break the cache – changing reasoning effort can wipe the whole cache – telling the agent its output was cut off will get it read what it missed

![Together AI](https://pbs.twimg.com/profile_images/2028879663221882886/sMzEKnKc_normal.jpg)

Together AI@togethercompute

coding agents resend the whole conversation on every turn. prefix caching keeps long sessions fast, but only if the harness and the inference engine both do their part.  
  
[@zainhas](https://x.com/zainhas) from Together and [@parthsareen](https://x.com/parthsareen) from [@ollama](https://x.com/ollama) wrote down what each side needs to get right.   
  
[together.ai/blog/making-op…](https://www.together.ai/blog/making-open-models-work-for-long-horizon-agentic-workloads)

[🔗 View Quoted Tweet](https://x.com/togethercompute/status/2122490284768624778)

💬0🔄0❤️3👀725📊1
