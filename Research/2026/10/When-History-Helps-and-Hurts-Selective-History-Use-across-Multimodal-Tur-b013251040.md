---
title: "When History Helps and Hurts: Selective History Use across Multimodal Turns"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11948"
tags: ["ReTurn", "多轮多模态", "历史使用"]
---

# When History Helps and Hurts: Selective History Use across Multimodal Turns

发布ReTurn基准评估多模态模型的选择性历史使用，13个模型准确率从单轮93.7%降至多轮72.3%。

[阅读原文](https://arxiv.org/abs/2610.11948)

## 内容

arXiv:2610.11948v2 Announce Type: replace
Abstract: Reliable multimodal interaction depends on selective use of conversational history: an earlier question may remain relevant while its previous answer is outdated, whereas a current request may depend on historical evidence despite conflicting new observations. Existing multi-turn evaluations rarely separate these history-use demands from underlying question difficulty. To address this gap, we introduce ReTurn, a benchmark of 7,000 base tasks spanning visual and audio evidence for evaluating selective history use. For task-carrying history, Reconfirm/Reground require applying a historical question to current media while varying historical agreement; for evidence-carrying history, Retrieve/Rebind require answering a current question using historical media while varying current-media competition. Each pair preserves the target question, media, and answer. Tasks support open-ended and multiple-choice evaluation, with matched single-turn counterparts serving as answerability references. Across 13 omni-modal, vision-language, and audio-language models, median model-level open-ended accuracy falls from 93.7% with direct input to 72.3% in conversation. Behavioral probes show that high question recall can coexist with weaker task application, while competing media can redirect answers away from historical targets. Supervised adaptation yields only partial gains. ReTurn provides a controlled framework for assessing whether multimodal models select and use the historical information required by each request.
