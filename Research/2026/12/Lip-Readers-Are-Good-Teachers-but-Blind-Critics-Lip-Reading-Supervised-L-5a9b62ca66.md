---
title: "Lip Readers Are Good Teachers but Blind Critics: Lip-Reading-Supervised Latent Diffusion for a Photoreal Digital Human"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05183"
tags: ["LatentSync", "唇读监督", "数字人"]
---

# Lip Readers Are Good Teachers but Blind Critics: Lip-Reading-Supervised Latent Diffusion for a Photoreal Digital Human

用唇读器监督微调LatentSync，提升MetaHuman口型可读性，60句词错率降至22%/32%。

[阅读原文](https://arxiv.org/abs/2612.05183)

## 内容

arXiv:2612.05183v1 Announce Type: new
Abstract: We make the mouth of a photoreal game-engine character (a MetaHuman) readable by fine-tuning a latent-diffusion lip-sync model, LatentSync 1.6, with the loss of an automatic lip reader. The lip reader scores a one-step estimate of the clean frames. Alongside it are a regulariser towards the stock model, a temporal term and a mouth reconstruction term. Two readers score the muted video: the optimisation reader (auto\_avsr) and a judge from another model family (AV-HuBERT). Comparisons are paired per clip in reader likelihood, on test sets that are each read once and then retired. On 60 Harvard sentences, written by others and unseen during development, the plain render has 75%/78% word error (auto\_avsr/AV-HuBERT), stock LatentSync 54%/67%, and the final system 22%/32%. A control trained identically but without the lip-reading term reads 68%/77%, against 21%/31% with it. The gain comes from the lip reader, not from adapting to the character. The readers are good teachers but blind critics. A person watching the outputs reported flicker, a twitch, a lack of expression and a smudged mouth interior. At the size first noticed, calibrated versions of these defects move the readers by at most 0.03 nats, against a fine-tuning gain of over 1 nat, and blurring the plain render's mouth makes it more readable. We trace the twitch to LatentSync's per-frame face alignment and fix it with temporal smoothing. Seams, stutter and the mouth interior are fixed with temporal co-denoising, native-rate rendering and a reconstruction term on renders lit to show the teeth, with no net loss of readability. The study covers one character, one voice and one non-blind viewer, with no human study. We document the full protocol and recipe, which used 73 US dollars of rented GPU time.
