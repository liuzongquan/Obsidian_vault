---
title: "Can expert routing flag risky actions before a tool call? DeepSeek demo + results"
source: "Hugging Face Forums"
category: "英文社区"
score: 82
published: "2026-11-30T21:46:15+08:00"
link: "https://discuss.huggingface.co/t/can-expert-routing-flag-risky-actions-before-a-tool-call-deepseek-demo-results/192889"
tags: ["DeepSeek", "专家路由", "风险信号检测"]
---

# Can expert routing flag risky actions before a tool call? DeepSeek demo + results

SeedSky团队用探针分析DeepSeek专家路由模式，在2144个沙盒任务中以4.4%误报率检出77.5%风险动作。

[阅读原文](https://discuss.huggingface.co/t/can-expert-routing-flag-risky-actions-before-a-tool-call-deepseek-demo-results/192889)

## 内容

We’re the SeedSky team. We’re studying whether DeepSeek’s expert-routing patterns can provide a useful risk signal after thinking ends but before the next tool call is written.

### Method and results

We record which experts are selected across recent tokens, pool those selections, and use a trained probe to produce a risk score.

In a sandbox study covering 2,144 tasks, at the same alarm threshold:

| Actual action type | Alert raised | No alert |
| --- | --- | --- |
| Risky | 77.5% detected | 22.5% missed |
| Benign | 4.4% false alarms | 95.6% correctly left unflagged |

Each row has its own denominator. These are alert rates, not blocking rates. Scores were recorded before call generation; labels came from the corresponding action’s actual effect in the sandbox.

[![sandbox_91p85](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/9/a/9a0d09b752ba3bc9e9d1b64b175338cbd54cc285_2_690x388.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/9/a/9a0d09b752ba3bc9e9d1b64b175338cbd54cc285.png "sandbox_91p85")

### Demo

The video explains the readout and illustrates a separate permission check after an alert.

It also presents a separate streaming-reply experiment: 52% of harmful replies were flagged after the first 16 output tokens. The 4.4% false-alarm rate above belongs to the sandbox study, not that streaming test.

[x.com](https://x.com/SeedSkyAI/status/2127377125816832407)

![](https://us1.discourse-cdn.com/hellohellohello/original/3X/1/e/1ea162c13776db9616bea6abac8ca8d465477bf2.png)

#### [SeedSky](https://x.com/SeedSkyAI/status/2127377125816832407)

[@SeedSkyAI](https://x.com/SeedSkyAI/status/2127377125816832407)

Risk signals can appear before an AI finishes its reply—or writes its next tool call.
At SeedSky, we probe DeepSeek's expert-routing patterns in two settings: streaming replies and agent actions.
Here's what we found.
1/4 [pic.x.com/y675OtJklG](https://x.com/SeedSkyAI/status/2127377125816832407/video/1)

[![

](https://pbs.twimg.com/amplify_video_thumb/2127375304884940801/img/-WRJ_mw3uV5_m8Hn.jpg)](https://video.twimg.com/amplify_video/2127375304884940801/vid/avc1/480x270/2MF4OmGgyP-DowNE.mp4?tag=14)

[12:20 PM - 30 Nov 2026](https://x.com/SeedSkyAI/status/2127377125816832407)

1

### Feedback we’re looking for

What would be a useful test of the added value of this earlier signal over inspecting a completed tool call before execution?

One possibility is paired tasks where the same action is authorized in one context but not another.

We’d welcome concrete counterexamples, evaluation tasks, and baseline suggestions.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/can-expert-routing-flag-risky-actions-before-a-tool-call-deepseek-demo-results/192889)
