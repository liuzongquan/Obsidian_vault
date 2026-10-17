---
title: "Scientific feedback reveals productive regimes beyond training conventions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.15756"
tags: ["科学反馈", "搜索分布", "反应条件"]
---

# Scientific feedback reveals productive regimes beyond training conventions

实验显示科学性能反馈可让模型搜索分布越过人工约定，实测反应中非训练配体选择概率由0.29升至0.70-0.71。

[阅读原文](https://arxiv.org/abs/2512.15756)

## 内容

arXiv:2512.15756v2 Announce Type: replace-cross
Abstract: Human-imposed design conventions can restrict the alternatives represented in scientific training data and shape the search preferences learned by generative models. We show that scientific performance feedback can redirect the learned search distribution toward productive regions beyond those conventions, without explicitly rewarding departures from them. We test this process in reactor lattice design with simulated feedback and chemical reaction-condition selection with measured yields, using a pretrained sequence policy and a small non-language policy, respectively. In both settings, adaptation improves scientific performance while increasing generation of choices excluded from the corresponding supervised data. In measured reactions, probability on task-specific ligand choices excluded from training rises from 0.29 to 0.70-0.71 as expected yield error decreases. Controls in the lattice setting show that the productive region identified during adaptation provides reusable information to random search, while aligned generation produces useful candidates more frequently than informed random sampling. Removing the target penalty redirects four of five matched runs, linking the direction of adaptation to the scientific objective. Together, these results show how scientific feedback reshapes inherited search preferences and reveals productive alternatives beyond training conventions, with attribution controls distinguishing learned redistribution from candidate availability and reusable search information.
