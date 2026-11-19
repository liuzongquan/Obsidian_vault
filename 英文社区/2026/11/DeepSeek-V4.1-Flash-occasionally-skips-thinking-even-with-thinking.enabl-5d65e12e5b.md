---
title: "DeepSeek-V4.1-Flash occasionally skips thinking even with thinking.enabled + reasoning_effort: max"
source: "Hugging Face Forums"
category: "英文社区"
score: 65
published: "2026-11-19T18:27:31+08:00"
link: "https://discuss.huggingface.co/t/deepseek-v4-1-flash-occasionally-skips-thinking-even-with-thinking-enabled-reasoning-effort-max/192140"
tags: ["DeepSeek-V4.1-Flash", "thinking跳过", "reasoning_effort"]
---

# DeepSeek-V4.1-Flash occasionally skips thinking even with thinking.enabled + reasoning_effort: max

用户反馈DeepSeek-V4.1-Flash即使开启thinking与max推理强度仍会稳定概率跳过思考。

[阅读原文](https://discuss.huggingface.co/t/deepseek-v4-1-flash-occasionally-skips-thinking-even-with-thinking-enabled-reasoning-effort-max/192140)

## 内容

I’m using DeepSeek-V4.1-Flash​ and enabling the reasoning mode via:

```
{
  "thinking": {
    "type": "enabled"
  },
  "reasoning_effort": "max"
}
```

# Observed behavior:

* The model sometimes does not enter the thinking/reasoning phase at all, even though thinking is explicitly enabled.
* This is not random noise: different user queries seem to have a stable per-query probability​ of “no thinking”. Same prompt → roughly same skip rate across runs (with temperature controlled).
* When it does think, outputs look correct.

# What I’d like to know:

1. Is this a known behavior / intentional routing decision (e.g. the model deciding a query doesn’t need reasoning)?
2. Or is it more likely a client/inference-server issue (thinking flag being dropped, streaming truncation, etc.)?
3. Any recommended way to force thinking for every request, or at least detect reliably when the thinking block is absent?

If anyone has seen similar symptoms or has debugging suggestions (logging the raw stream, checking token types, specific sampling params), I’d really appreciate it.

Thanks!

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/deepseek-v4-1-flash-occasionally-skips-thinking-even-with-thinking-enabled-reasoning-effort-max/192140)
