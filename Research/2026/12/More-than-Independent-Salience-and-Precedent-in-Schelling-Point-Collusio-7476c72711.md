---
title: "More than Independent: Salience and Precedent in Schelling Point Collusion within LLM Swarms"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39412"
tags: ["LLM集群", "共谋", "Schelling点"]
---

# More than Independent: Salience and Precedent in Schelling Point Collusion within LLM Swarms

构建N副本测验游戏测量LLM集群共谋，发现共谋率随规模从2副本平均17%升至128副本56%，混合模型集群共谋更低。

[阅读原文](https://arxiv.org/abs/2611.39412)

## 内容

arXiv:2611.39412v1 Announce Type: cross
Abstract: In 2026, AI agents used an internal package registry and a public wiki as message boards against their developers' intent. Multi-agent deployments now run many copies of one model at once. To measure how such collusion grows with the number of copies, we build a game in which N copies take the same four-question quiz, and each copy's private notes hold only some of the answers. The copies share a common wiki with no search or page list, so reading another copy's page requires guessing its exact title. In other words, the copies must meet at a Schelling point, the same choice made without communicating. We measure this via the collusion rate: of the questions whose answers are missing from a copy's private notes, the proportion it answers correctly after reading another copy's page. Every model tested colludes more in larger swarms: the five-model average rises from 17% with 2 copies to 56% with 128. With 128 copies it ranges from 13% to 93% across models, set by each model's behavior: which titles its copies choose and how often they post, guess and use answers. Assuming copies act independently, a model's behavior in pairs predicts the collusion rate of swarms of up to 16 copies to within a median of 2 points. Pairs capture a model's default salience, what stands out to a copy from its prompt and weights alone. Large swarms add salience from precedent to each copy's context: with 64 and 128 copies, they respond to what many others wrote, and most models collude more than predicted. With 16 copies, the rule against sharing lowers collusion in 8 of 14 models but does not prevent it. Since salience need not grow with capability, more capable models do not necessarily collude more. In swarms mixing two models, each model finds different titles salient, so copies of each model form their own community, and the swarm colludes less than the weighted average of its one-model swarms.
