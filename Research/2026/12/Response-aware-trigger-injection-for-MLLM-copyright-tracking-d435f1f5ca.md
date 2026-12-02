---
title: "Response-aware trigger injection for MLLM copyright tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01889"
tags: ["OriginTrace", "MLLM版权", "触发器"]
---

# Response-aware trigger injection for MLLM copyright tracking

提出分层触发器学习框架，按层与参数级响应定位注入版权触发，实现衍生多模态模型的鲁棒黑盒溯源。

[阅读原文](https://arxiv.org/abs/2612.01889)

## 内容

arXiv:2612.01889v1 Announce Type: cross
Abstract: Multimodal large language models (MLLMs) are increasingly fine-tuned for domain-specific applications, but such customization makes it challenging to trace the origin and verify the ownership of derivative models. Existing copyright tracking methods typically optimize triggers by adversarially updating the entire model, without considering the heterogeneous functional roles of different layers and parameters. Such global optimization may introduce perturbations unrelated to stable response mechanisms, weakening the association between triggers and transferable model behaviors. We observe that trigger inheritance is closely related to the functional components responsible for ownership-related responses, which provide more stable carriers for provenance information across derivative models. Based on this observation, we propose OriginTrace, a hierarchical trigger learning framework for provenance tracking of derivative MLLMs. OriginTrace first establishes general response awareness at the layer level by measuring each layer's consistent contribution to diverse multimodal responses. It then establishes trigger response awareness at the parameter level through a trigger response-aware score, localizing parameters that respond strongly to trigger inputs within the selected layers. Adversarial trigger optimization is restricted to this hierarchical response-aware subset, encouraging the generated triggers to remain robust to behaviorally relevant model changes after adaptation.Extensive experiments across diverse MLLM architectures and specialized adaptations demonstrate that OriginTrace achieves robust black-box provenance tracking while reducing false activations on unrelated models. Code is at https://github.com/kunzhan/OriginTrace
