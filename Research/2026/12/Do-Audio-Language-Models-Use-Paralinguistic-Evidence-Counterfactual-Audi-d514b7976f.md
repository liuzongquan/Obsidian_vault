---
title: "Do Audio Language Models Use Paralinguistic Evidence? Counterfactual Audits for Response Evaluation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.06718"
tags: ["反事实审计", "副语言", "音频语言模型"]
---

# Do Audio Language Models Use Paralinguistic Evidence? Counterfactual Audits for Response Evaluation

提出反事实审计方法，固定转写只变副语言线索，发现音频语言模型评委常不真正依赖语音信息。

[阅读原文](https://arxiv.org/abs/2608.06718)

## 内容

arXiv:2608.06718v3 Announce Type: replace
Abstract: Audio-language models (ALMs) are increasingly used as judges for speech-to-speech systems, but a judge that receives audio may not actually use paralinguistic evidence. We introduce counterfactual audits for paralinguistic response evaluation. Each audit item holds the transcript fixed while varying affect, prosody, or the timing of an affective shift, forcing a valid judge to track the audio cue rather than lexical content or response style. We evaluate ALM judges using a native pairwise judgment task and a contrastive matching control, then further decompose each item into its constituent perception and response-mapping skills. Across Gemini, GPT, and open audio models, we find that contrastive success often overstates native judge reliability, and similar aggregate accuracies can hide different failure modes. These results suggest that current ALM judges require thorough behavioral audits before being used for automatic speech-to-speech evaluation.
