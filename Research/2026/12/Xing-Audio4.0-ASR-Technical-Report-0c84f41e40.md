---
title: "Xing-Audio4.0-ASR Technical Report"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01575"
tags: ["Xing-Audio", "生成式ASR", "MoE"]
---

# Xing-Audio4.0-ASR Technical Report

提出生成式语音识别范式与Xing-Audio4.0统一语音模型，Domino推测解码加速3.67至7.98倍。

[阅读原文](https://arxiv.org/abs/2612.01575)

## 内容

arXiv:2612.01575v1 Announce Type: new
Abstract: Traditional Automatic Speech Recognition (ASR) focuses primarily on verbatim transcription, limiting its ability to support text normalization, disfluency removal, dialect translation, and contextual adaptation. We introduce Generative Speech Recognition (GSR), an instruction-following, audio-grounded paradigm with four progressive levels: Verbatim Transcription, Normalized Reformulation, Semantic Reformulation, and Speech-Grounded Structuring. Based on GSR, we present Xing-Audio4.0-ASR, a unified speech foundation model integrating a speech encoder, a Mixture-of-Experts (MoE) adapter, a CTC auxiliary branch, and a pretrained Large Language Model (LLM). We further propose Domino, a speculative decoding framework that accelerates autoregressive generation by 3.67x-7.98x through parallel block drafting and low-rank logit-space correction. Trained on a large-scale corpus covering 13 language and dialect categories and 60 regional varieties, Xing-Audio4.0-ASR adopts a three-stage pipeline involving ReCoT self-distillation, structured fine-tuning, and reinforcement learning with verifiable rewards. We evaluate the model using GSREval, public benchmarks, and internal telecommunications datasets, covering ASR, dialect translation, contextual understanding, summarization, speaker diarization, and turn state detection. Results demonstrate competitive performance, including 25.48% WER on GigaSpeechBench, 11.95% WER on WenetSpeech dialect subsets, 4.61%-5.90% DER on public meeting benchmarks, and up to 98.92% turn detection accuracy. Evaluation scripts and protocols will be released to support reproducible research.
