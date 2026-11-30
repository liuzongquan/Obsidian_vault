---
title: "The Right Source Is Not Enough: Understanding History Interference in Speech-LLM Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05124"
tags: ["语音LLM", "历史干扰", "注意力Key"]
---

# The Right Source Is Not Enough: Understanding History Interference in Speech-LLM Memory

通过激活修补与线性探针分析语音LLM的历史干扰，发现无关话语经选项位置的注意力Key影响答案，源关联可解码不代表证据被正确使用。

[阅读原文](https://arxiv.org/abs/2611.05124)

## 内容

arXiv:2611.05124v2 Announce Type: replace-cross
Abstract: Speech large language models retain past utterances to support multi-turn conversations. Yet remembering an event does not ensure that its information is used only when relevant. We investigate why irrelevant utterances in the dialogue history change answers even when the queried event remains represented. Using controlled changes to dialogue history, linear probes, and activation patching in MOSS-Audio and MiMo-Audio, we find that source associations remain decodable on most distractor errors. In multiple-choice QA, interference can persist in question and option states after later access to the irrelevant utterance is blocked, whereas corresponding open-ended errors nearly disappear under the tested blocking conditions. The score shifts induced by early feed-forward gate interventions depend largely on the attention Key vectors at answer option positions. Redistributing attention over the option tokens shifts answer scores even when the corresponding Values and total attention to these tokens are held fixed. On matched pairs where changing only an irrelevant utterance flips correctness, patching these Keys from a correct run repairs most errors, while jointly transferring Keys and Values from the incorrect run often reproduces the same wrong choice. These findings show that recoverable source associations do not ensure correct evidence use: irrelevant past utterances can influence answer selection through later attention over competing options.
