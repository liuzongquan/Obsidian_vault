---
title: "Designing Behavioral Profiles for Language Model Simulation of Out-of-Distribution Human Behavior"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00661"
tags: ["行为画像", "LLM模拟", "分布外"]
---

# Designing Behavioral Profiles for Language Model Simulation of Out-of-Distribution Human Behavior

研究用LLM构建行为画像模拟人类行为，单特征画像在多项博弈实验中预测优于无画像与通用人格

[阅读原文](https://arxiv.org/abs/2611.00661)

## 内容

arXiv:2611.00661v2 Announce Type: replace
Abstract: Large language models (LLMs) are increasingly used to simulate human behavior, but which descriptions of people improve prediction when experimental designs change remains unclear. We develop a framework that draws candidate behavioral features from the literature and constructs profiles from earlier human experiments. An LLM-based profile generator assigns feature values from observed actions, messages, and surveys; a separate LLM simulates behavior using these profiles. By comparing simulated and observed outcomes in the training data, we select profile contents through forward feature selection, adding features while they improve prediction. We then evaluate the selected contents without modification against outcomes from new participants under new designs. Across 616 public-goods games, 144 multi-party bargaining games, and 1,480 generalized 11--20 money-request designs, leading one-feature profiles predict human outcome distributions better than no profile or general-purpose personas. Profiles with more features provide no clear additional benefit, and features' relative predictive value largely persists across learning and validation. Using profiles from one game family to simulate another produces uneven gains and can make predictions less accurate than simulations without profiles. The framework makes the choice of behavioral information a testable part of simulation design, helping researchers assess which descriptions remain useful as experimental conditions change.
