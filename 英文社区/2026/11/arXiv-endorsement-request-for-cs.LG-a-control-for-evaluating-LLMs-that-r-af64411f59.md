---
title: "arXiv endorsement request for cs.LG: a control for evaluating LLMs that read neural-network weights"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-10T13:09:36+08:00"
link: "https://discuss.huggingface.co/t/arxiv-endorsement-request-for-cs-lg-a-control-for-evaluating-llms-that-read-neural-network-weights/191619"
tags: ["C2控制", "权重读取", "arXiv背书"]
---

# arXiv endorsement request for cs.LG: a control for evaluating LLMs that read neural-network weights

研究者提出 C2 反事实控制：置换网络末层列以改变功能但保持奇异值不变，用于评估 LLM 读取权重的能力；24 个网络试点结果有限。

[阅读原文](https://discuss.huggingface.co/t/arxiv-endorsement-request-for-cs-lg-a-control-for-evaluating-llms-that-read-neural-network-weights/191619)

## 内容

Hi all,

I’m a graduate student at the University at Buffalo, submitting to arXiv for the first time. I’m looking for an endorsement in **cs.LG**.

**Paper:** *C2: A Spectrum-Preserving Counterfactual Control for LLM Weight-Reader Evaluations*

Recent work reports that LLMs can read raw neural-network weights. A reader can succeed by recognising surface statistics rather than following the computation, and function-preserving controls such as neuron permutations can’t tell these apart. C2 permutes the columns of a network’s final layer, which changes its function but keeps that layer’s singular values, norm and entry multiset fixed. The note gives exact transforms, a frozen prompt manifest, tool-locked readers, a no-weights baseline and free behavioural baselines.

The results are modest and reported as such. In an exploratory 24-network pilot, one frontier reader route followed the rewired function on every input. That doesn’t separate fingerprints from mental execution, because the networks are small enough to compute by hand. Offline checks on public model zoos found no setting where weight statistics predict accuracy. An open-weight model given no reasoning scored no better than guessing.

* Endorsement code: **JSAHRZ** (enter it at [Log in to arXiv | arXiv e-print repository](https://arxiv.org/auth/endorse))
* About me: <https://www.vaishakgkumar.com/>
* I’m happy to send the full PDF to anyone considering endorsing. The code and data will be public when the paper is posted.

Thanks for reading.

Vaishak Girish Kumar

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/arxiv-endorsement-request-for-cs-lg-a-control-for-evaluating-llms-that-read-neural-network-weights/191619)
