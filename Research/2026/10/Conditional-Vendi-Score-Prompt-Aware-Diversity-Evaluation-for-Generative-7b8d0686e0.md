---
title: "Conditional Vendi Score: Prompt-Aware Diversity Evaluation for Generative AI Models and LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2411.02817"
tags: ["条件Vendi", "多样性评估", "提示条件"]
---

# Conditional Vendi Score: Prompt-Aware Diversity Evaluation for Generative AI Models and LLMs

提出Conditional-Vendi与Conditional-RKE，从条件熵出发分离提示诱导与模型诱导的生成多样性。

[阅读原文](https://arxiv.org/abs/2411.02817)

## 内容

arXiv:2411.02817v3 Announce Type: replace-cross
Abstract: Generative models guided by text prompts are widely evaluated for fidelity and prompt alignment, yet their ability to produce diverse outputs remains underexplored. Existing diversity metrics such as Vendi and RKE, which are based on the von Neumann and R\'enyi entropies of kernel matrices, were developed for unconditional models and cannot distinguish prompt-induced from model-induced variability. We address this gap by introducing \textit{Conditional-Vendi} and \textit{Conditional-RKE}, diversity measures derived from the conditional entropy of positive semidefinite matrices. These scores isolate model-induced diversity in prompt-guided generation, with Conditional-RKE enjoying an $O(1/\sqrt{n})$ convergence rate. For Conditional-Vendi, we introduce a truncated-spectrum approximation that yields scalable and consistent estimates. Experiments on text-to-image, image-captioning, and LLM tasks show that the conditional scores recover ground-truth diversity orderings and can also guide diffusion models toward more diverse samples. The codebase is available at https://github.com/mjalali/conditional-vendi.
