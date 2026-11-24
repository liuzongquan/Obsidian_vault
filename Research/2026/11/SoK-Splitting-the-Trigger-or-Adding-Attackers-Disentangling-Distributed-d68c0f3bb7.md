---
title: "SoK: Splitting the Trigger or Adding Attackers? Disentangling Distributed Backdoor Attacks in Federated Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28491"
tags: ["联邦学习", "分布式后门", "DBA"]
---

# SoK: Splitting the Trigger or Adding Attackers? Disentangling Distributed Backdoor Attacks in Federated Learning

系统化梳理联邦学习分布式后门攻击，并通过875组实验区分增加攻击者与拆分触发器的影响。

[阅读原文](https://arxiv.org/abs/2611.28491)

## 内容

arXiv:2611.28491v1 Announce Type: cross
Abstract: Distributed backdoor attacks split a trigger among several federated learning clients, so that the backdoor appears only in the aggregated model. Since DBA, a line of work has reported that such attacks are stronger, more persistent, and stealthier than a single attacker with the full trigger. We systematize this literature and test this belief. We code nineteen primary studies and fifteen papers that evaluate against DBA. The reported advantage is rarely measured against a complete trigger delivered by the same attackers, and none of the fifteen evaluations tests whether individual pieces remain effective. We then run 875 paired federated runs that separate adding attackers from splitting the trigger. In our image experiments, adding attackers raised attack success in every seed of all 30 cells where we measured it, by 7.5 to 83.4 percentage points on average. Splitting the trigger among the same attackers had a smaller effect, and its sign depended on the piece layout, the allocation, and the attackers' local training. With DBA's compact layout, splitting lowered attack success on CIFAR-10. A larger penalty on small CNNs vanished once the attackers trained longer, and an FCBA-style allocation gained a few points. Widely separated pieces helped on CIFAR-10, its grayscale version, and GTSRB. No model required all pieces. Neural Cleanse suppressed single pieces together with the full trigger, but split backdoors with separated pieces survived it better than complete ones. We derive reporting requirements for attack and defense evaluations.
