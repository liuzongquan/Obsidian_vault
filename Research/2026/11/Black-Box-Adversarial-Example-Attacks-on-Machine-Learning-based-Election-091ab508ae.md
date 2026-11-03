---
title: "Black-Box Adversarial Example Attacks on Machine Learning based Election Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02166"
tags: ["选举系统", "黑盒攻击", "选票分类"]
---

# Black-Box Adversarial Example Attacks on Machine Learning based Election Systems

系统评估选票分类模型的11种黑盒对抗攻击，并物理打印扫描2万样本检验真实世界鲁棒性。

[阅读原文](https://arxiv.org/abs/2611.02166)

## 内容

arXiv:2611.02166v1 Announce Type: cross
Abstract: Machine learning models have shown exceptional accuracy for ballot classification in election systems. Recent research has demonstrated that these ballot classification models are vulnerable to adversarial example attacks. This is a critical security issue because a successful attack could alter the outcome of an election and undermine the democratic process. However, all adversarial example attacks in the voting domain have assumed a white-box threat model, where the classifier parameters are known. In this work, we advance the field of machine learning in election systems by analyzing a realistic black-box adversary. We implement and evaluate eleven state-of-the-art black-box attacks: query based attacks ADBA, Square, SurFree, RayS, and SA-MOO. We also test adaptive transfer based black-box attacks with APGD-$l\_\infty$, APGD-$l\_2$, APGD-$l\_1$, PGD $l\_0$, PGD $l\_0$+$l\_\infty$, and PGD $l\_0$+$\sigma$. Our attacks span multiple different norms ($l\_\infty$, $l\_2$, $l\_1$, and $l\_0$) and three different black-box adversarial threat models (decision based, score based and transfer based). In addition to digital analyses, we physically print and scan $20,000$ adversarial examples to evaluate the real-world performance of different black-box attacks. Our finding demonstrate an even larger physical-digital robustness gap exists for black-box adversarial examples than for white-box adversarial examples. Lastly, we conduct the first ever adversarial example transferability study in the voting domain and test adversarial training and barrier zones as two possible black-box defense strategies.
