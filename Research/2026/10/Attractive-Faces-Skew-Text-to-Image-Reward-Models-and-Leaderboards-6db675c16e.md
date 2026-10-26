---
title: "Attractive Faces Skew Text-to-Image Reward Models and Leaderboards"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28195"
tags: ["吸引力偏差", "偏好模型", "文生图榜单"]
---

# Attractive Faces Skew Text-to-Image Reward Models and Leaderboards

发现人脸吸引力盖过图像质量影响偏好判断，扭曲Elo榜单并促使模型偏向年轻女性面孔。

[阅读原文](https://arxiv.org/abs/2610.28195)

## 内容

arXiv:2610.28195v2 Announce Type: replace
Abstract: Human preference is now central to the evaluation, guidance, finetuning, and ranking of text-to-image models. However, the susceptibility of human preferences to bias in image generation remains underexplored. We identify a key observation: for human faces, perceived attractiveness overrides image quality in preference judgments, even when comparing real photographs of comparable fidelity. In a controlled user study, annotators rank more attractive faces as higher quality, even when unattractive real faces are compared with attractive AI-generated ones. We examine the downstream consequences of this bias. Firstly, simulating Elo rankings from user study data shows attractiveness can distort a leaderboard's ranking, elevating synthetic attractive faces over real, unattractive ones. Secondly, the same bias reappears in the human preference models. Editing 40 annotated facial attributes in isolation, we find that attractiveness is the strongest correlate of score for four of five human preference models (PickScore, MPS, HPSv2.1, HPSv3), and the strongest predictor of score in regression analysis. We further show that preference aligned generation shifts faces toward younger, more feminine faces, and can override explicit prompts for unattractive faces, thereby limiting user control. Finally, we explore mitigation strategies, both for data collection and post training on human preference models. These findings highlight the need for preference models that disentangle image quality from human cognitive bias, enabling more reliable evaluation.
