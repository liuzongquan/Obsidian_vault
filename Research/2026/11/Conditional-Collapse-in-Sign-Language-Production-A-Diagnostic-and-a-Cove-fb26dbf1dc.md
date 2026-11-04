---
title: "Conditional Collapse in Sign Language Production: A Diagnostic and a Coverage Argument"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.01643"
tags: ["符号语言生成", "条件坍塌", "评测指标"]
---

# Conditional Collapse in Sign Language Production: A Diagnostic and a Coverage Argument

指出符号语言生成的条件坍塌问题，用三级诊断发现忠实度与FID不相关。

[阅读原文](https://arxiv.org/abs/2606.01643)

## 内容

arXiv:2606.01643v2 Announce Type: replace
Abstract: The goal of Sign Language Production (SLP) is to translate natural language text into corresponding sign language movements performed by a virtual avatar. The quality of the generated motion is typically evaluated by a motion-space Frechet distance (FID) and back-translation BLEU score on benchmarks such as How2Sign. The existing approaches can improve both metrics substantially while the underlying generator fails to represent the input sentence, a failure we call conditional collapse. In this work we propose to evaluate the generated motion at three independent levels: (tau1) initial-pose conditioning, (tau2) output diversity, and (tau3) target faithfulness. We compute these as pairwise-distance ratios using latent representations of a frozen motion autoencoder (MoAE), judged against each dataset's own GT-vs-GT reference. We evaluate diffusion and regression SLP models on How2Sign, including a re-implemented Neural Sign Actors, and show that tau3 faithfulness is never attained, while FID varies by nearly two orders of magnitude and is uncorrelated with faithfulness. We then apply the same models and diagnostic to Phoenix-2014T, CSL-Daily, and gloss-level ASL3DWord and show that faithfulness varies proportionally to how densely the training sentences cover the test conditions (conditioning coverage) and not corpus size. The smaller but densely covered Phoenix-2014T and ASL3DWord datasets generate faithful sign motion, while CSL-Daily follows the input text yet falls short of sign language faithfulness. Using the largest, open-domain How2Sign dataset, the models collapse at every scale. We introduce two measurements of the text data that rank the corpora in the order of how densely the training sentences fill the embedding space, and how close each test sentence lies to its nearest training sentence.
