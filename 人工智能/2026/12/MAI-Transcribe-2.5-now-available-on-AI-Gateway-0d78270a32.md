---
title: "MAI-Transcribe-2.5 now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 73
published: "2026-12-03T08:00:00+08:00"
link: "https://vercel.com/changelog/mai-transcribe-2-5-now-available-on-ai-gateway"
tags: ["MAI-Transcribe 2.5", "AI Gateway", "语音转写"]
---

# MAI-Transcribe-2.5 now available on AI Gateway

微软 MAI-Transcribe 2.5 上线 Vercel AI Gateway，1 小时音频 6 秒内转写、支持 65 语种与说话人分离。

[阅读原文](https://vercel.com/changelog/mai-transcribe-2-5-now-available-on-ai-gateway)

## 内容

[MAI-Transcribe-2.5](https://vercel.com/ai-gateway/models/mai-transcribe-2.5) from Microsoft AI is now available on [AI Gateway](https://vercel.com/ai-gateway) for transcribing recorded audio.

It processes an hour of audio in under six seconds across 65 languages, with speaker diarization for multi-speaker recordings such as meetings, interviews, and support calls, and support for up to 10,000 custom keywords per request for domain-specific terms like product, medical, legal, or customer names.

On independent benchmarks, MAI-Transcribe-2.5 ranks #1 on FLEURS across 64 languages, #1 on David AI's multilingual leaderboard (21 languages) and speaker-attributed transcription benchmark, and achieves the lowest error rate on WildASR for noisy, accented, and far-field audio.

For real-time transcription over WebSockets, AI Gateway also supports [MAI-Transcribe-2 Streaming](https://vercel.com/ai-gateway/models/mai-transcribe-2-streaming) (`microsoft/mai-transcribe-2-streaming`), which returns partial transcripts as speech arrives across 60 languages.

Call MAI-Transcribe-2.5 through the [AI SDK](https://vercel.com/docs/ai-gateway/sdks-and-apis/ai-sdk) with `transcribe` using `microsoft/mai-transcribe-2.5` as the model name:

Try MAI-Transcribe-2.5 in the [model playground](https://vercel.com/ai-gateway/models/mai-transcribe-2.5).

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-in [custom reporting](https://vercel.com/changelog/custom-reporting-ai-gateway), [Zero Data Retention support](https://vercel.com/blog/zdr-on-ai-gateway), [budgets for API keys](https://vercel.com/docs/ai-gateway/authentication-and-byok/api-keys), [routing rules](https://vercel.com/docs/ai-gateway/models-and-providers/routing-rules), and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including on [Bring Your Own Key](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok) (BYOK) requests.

You can view [all transcription models](https://vercel.com/ai-gateway/models?type=transcription) available on AI Gateway, or start from the [speech quickstart](https://vercel.com/docs/ai-gateway/getting-started/speech).

[Read more](https://vercel.com/changelog/mai-transcribe-2-5-now-available-on-ai-gateway)
