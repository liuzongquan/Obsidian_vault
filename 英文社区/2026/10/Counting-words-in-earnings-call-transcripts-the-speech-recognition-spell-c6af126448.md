---
title: "Counting words in earnings call transcripts: the speech-recognition spellings that break the counts"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-10-27T08:01:11+08:00"
link: "https://discuss.huggingface.co/t/counting-words-in-earnings-call-transcripts-the-speech-recognition-spellings-that-break-the-counts/191048"
tags: ["ASR转写", "词频统计", "Agentic"]
---

# Counting words in earnings call transcripts: the speech-recognition spellings that break the counts

作者分享财报电话会转写文本词频统计经验，列举 agentic、IEEPA、Claude 等词的语音识别拼写变体与匹配规则。

[阅读原文](https://discuss.huggingface.co/t/counting-words-in-earnings-call-transcripts-the-speech-recognition-spellings-that-break-the-counts/191048)

## 内容

I count words across earnings call transcripts (how often S&P 500 companies say “agentic”, “tariff refund” and so on), and most of the work turned out to be speech-recognition spellings rather than the counting itself. A few that bit me, in case they help anyone doing text analysis on ASR output of business speech:

**Words that arrive split or respelled.** “Agentic” comes through as “agentec”, “agentech”, “a gentic” and “a genetic”. The first three are safe to count. “A genetic” isn’t, because it also catches real genetics talk on healthcare calls, so I only count it when the next word is AI, commerce, workflows or a similar term.

**Acronyms.** “IEEPA”, the law behind the tariffs the Supreme Court struck down in February, shows up as “IEPA” and other variants, so a literal match undercounts exactly the quarters where it matters most.

**New words with no settled spelling.** “Neocloud” arrives as “neocloud”, “neo cloud” and “neo-cloud”, sometimes all three on the same call, so the match has to allow a space or hyphen.

**Names that are also people.** “Claude” needs an AI term within about 90 characters, because executives and board members are named Claude. FedEx’s interim CFO is Claude Russ, so without that rule FedEx would look like it discusses Anthropic’s model on its recent calls.

**Product names on their owner’s calls.** “Gemini”, “Copilot” and “Llama” are counted only on other companies’ calls. On Alphabet’s, Microsoft’s and Meta’s own calls they’re product updates, not a sign that other companies are adopting them.

**A change in the transcription process.** Most of my transcripts before 2026 and after come from different transcription processes, which is a quiet way to manufacture a trend. Where both were common in the same quarter (July to September 2025) they gave similar shares: 11.7% and 12.0% of calls used “agentic”, and 61.8% and 60.8% mentioned AI. Close enough that I trust the series, but I’d want that kind of overlap check before trusting any word trend across a pipeline change.

The write-up with the full counting rules: [Agentic AI Has Overtaken Generative AI on Earnings Calls - Equibles](https://equibles.com/research/agentic-ai-has-overtaken-generative-ai-on-earnings-calls-evidence-from-5-305-s-p-500-calls)

How do others handle domain vocabulary in ASR output? I’ve been using hand-written variant lists, which works for a handful of terms but doesn’t scale. I’ve wondered whether biasing the decoder with a domain word list (an initial prompt, or hotword boosting) beats correcting after the fact, and I’d be curious what has worked for people.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/counting-words-in-earnings-call-transcripts-the-speech-recognition-spellings-that-break-the-counts/191048)
