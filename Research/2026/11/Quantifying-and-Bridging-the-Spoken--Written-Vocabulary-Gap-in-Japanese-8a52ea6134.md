---
title: "Quantifying and Bridging the Spoken--Written Vocabulary Gap in Japanese TTS with Large-Scale Ruby-Guided Speech Synthesis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37197"
tags: ["日语TTS", "汉字读音", "合成语音"]
---

# Quantifying and Bridging the Spoken--Written Vocabulary Gap in Japanese TTS with Large-Scale Ruby-Guided Speech Synthesis

量化日语书面与口语词汇差距，构建13.9万小时ruby引导合成数据HTR，使目标句纯文本TTS准确率从52.9%升至92.3%。

[阅读原文](https://arxiv.org/abs/2611.37197)

## 内容

arXiv:2611.37197v1 Announce Type: new
Abstract: Text-to-speech (TTS) models learn pronunciation from transcribed speech but must read written text, whose vocabulary is often rare in speech. This gap is especially severe in Japanese, where many written kanji words are rarely spoken and hard to read from their characters. We quantify this gap and bridge it with large-scale synthetic speech. Comparing 247k hours of podcast transcripts with written text, we find nearly twice as many distinct kanji words in writing at equal size, and 9.4% of written sentences with kanji contain a word seen fewer than ten times in podcasts. Our pilot experiment shows that difficult readings require hundreds of exposures per word. We therefore build the HardToRead (HTR) Dataset: 139k hours (59M verified utterances) covering 126k speech-rare, writing-frequent word-reading pairs misread by the base model, synthesized by a ruby-guided teacher given each reading. On SpeechFreq-Yomi, our 15,150-sentence pronunciation benchmark stratified by transcript frequency, adding the HTR Dataset to podcast fine-tuning raises plain-text TTS accuracy on targeted sentences from 52.9% to 92.3% and matches the ruby-guided teacher on words absent from the transcripts.
