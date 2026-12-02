---
title: "Fish Audio S3 Pro and Transcribe 2 Pro now available on AI Gateway for free"
source: "Vercel News"
category: "人工智能"
score: 75
published: "2026-12-02T08:00:00+08:00"
link: "https://vercel.com/changelog/fish-audio-s3-pro-and-transcribe-2-pro-now-available-on-ai-gateway-for-free"
tags: ["Fish Audio", "S3 Pro", "AI Gateway"]
---

# Fish Audio S3 Pro and Transcribe 2 Pro now available on AI Gateway for free

Vercel AI Gateway上线Fish Audio的S3 Pro语音合成与Transcribe 2 Pro语音转写，年底前免费。

[阅读原文](https://vercel.com/changelog/fish-audio-s3-pro-and-transcribe-2-pro-now-available-on-ai-gateway-for-free)

## 内容

[Fish Audio's S3 Pro](https://vercel.com/ai-gateway/models/s3-pro) text-to-speech model and [Transcribe 2 Pro](https://vercel.com/ai-gateway/models/transcribe-2-pro) speech-to-text model are now available on AI Gateway.

Both models are free through December 31.

S3 Pro is Fish Audio's text-to-speech model for voice agents, with lower latency and more natural, accurate speech than its S2 models. It works with the same Fish Audio voices as earlier models. Text is measured in UTF-8 bytes, so characters outside ASCII, such as Japanese or accented letters, count as more than one character.

* `fish-audio/s3-pro-free` is the same S3 Pro model on Fish Audio's free endpoint. It is slower and has no latency or uptime guarantees, so use it for batch work rather than realtime voice.
* Transcribe 2 Pro transcribes recordings with better accuracy and speaker diarization. The transcript marks each speaker with a token such as `<|speaker:0|>`, and the timestamped segments go down to individual words.

## Text-to-speech

Generate spoken audio from text with `generateSpeech` and write the result:

## Speech-to-text

Transcribe recordings into text with `transcribe`. The audio can be a buffer, a base64 string, or a URL:

## Playground

You can also try S3 Pro and Transcribe 2 Pro without writing any code. Open the [models page](https://vercel.com/ai-gateway/models), click into a model, and send text or audio to hear or read the result in your browser.

For a full overview of audio models, see the [speech quickstart](https://vercel.com/docs/ai-gateway/getting-started/speech). For more detail on the provider, see the [Fish Audio AI SDK docs](https://ai-sdk.dev/providers/ai-sdk-providers/fish-audio). You can view [all Fish Audio models](https://vercel.com/ai-gateway/models/providers/fish-audio) available on AI Gateway.

[Read more](https://vercel.com/changelog/fish-audio-s3-pro-and-transcribe-2-pro-now-available-on-ai-gateway-for-free)
