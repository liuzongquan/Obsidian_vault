---
title: "The Depth of a Prediction: Where Language Models Resolve a Word Predicts Human Reading Time"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25970"
tags: ["tuned lens", "resolution depth", "阅读时间预测"]
---

# The Depth of a Prediction: Where Language Models Resolve a Word Predicts Human Reading Time

用tuned lens读取各层surprisal轨迹，发现模型越晚确定预测的词，人类读取时间越长，分辨率深度带来预测增益。

[阅读原文](https://arxiv.org/abs/2611.25970)

## 内容

arXiv:2611.25970v1 Announce Type: new
Abstract: Surprisal from a language model's final layer predicts how long people read a word, yet the model computes its prediction across many layers. We read each word's prediction at every layer with the tuned lens and summarize this layerwise surprisal trajectory by its resolution depth, the depth around which its change is centered. On eight English eye-tracking and self-paced reading corpora (81,957 words) and ten GPT-2, OPT and Pythia models, words that a model resolves later, and the words after them, are read more slowly than equally surprising words. Resolution depth improves held-out prediction beyond final-layer surprisal, entropy and the best single layer by 0.26 millinats per word (pooled p = 0.001), about a third of entropy's gain, and each model family gains, GPT-2 and Pythia through one corpus each. The net gain varies between corpora (random-effects mean 0.07, p = 0.37); against layer-shuffled depth, which adds as many coefficients, it is positive in seven of eight corpora (random-effects mean 0.23, p = 0.016), and untrained networks show no gain under the logit lens. Pooled over corpora, the effect holds with corrected word probabilities and beyond first-to-last-layer divergences, and a whole-trajectory functional regression adds no significant information beyond resolution depth.
