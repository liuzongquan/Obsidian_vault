---
title: "Open-source visual quality inspection with entropy-gated kNN refinement"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-10-31T15:03:41+08:00"
link: "https://discuss.huggingface.co/t/open-source-visual-quality-inspection-with-entropy-gated-knn-refinement/191257"
tags: ["熵门控kNN", "视觉质检", "缺陷检测"]
---

# Open-source visual quality inspection with entropy-gated kNN refinement

作者开源工业视觉质检原型，用预测熵决定是否查询参考嵌入库并以kNN投票修正不确定预测，征求评估方法反馈。

[阅读原文](https://discuss.huggingface.co/t/open-source-visual-quality-inspection-with-entropy-gated-knn-refinement/191257)

## 内容

Hi everyone! I’m a contributor to hmg-physical-quality-decision-ai, sharing this in a personal capacity.

The project detects objects as oriented bounding boxes and classifies them as GOOD or BAD, with weld inspection as the first use case. It includes a CLI, API, and web UI.

The interesting part is the decision pipeline: it aggregates predictions across test-time augmentations, uses prediction entropy to decide when to consult a reference embedding bank, and applies kNN voting to refine uncertain predictions.

It’s a prototype, and I’d love feedback on the evaluation:

• How would you compare classifier-only, always-on kNN, and entropy-gated kNN on the same detected crops?  
• How would you measure rare-defect recall while separating detection misses from classification errors?

Code and examples:

Repository
[hyundaimotorgroup/hmg-physical-quality-decision-ai](https://github.com/hyundaimotorgroup/hmg-physical-quality-decision-ai)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/2/7/273a64b3b58946738bdd6d31d238e79c51aa86c3_2_690x344.png)

### [GitHub - hyundaimotorgroup/hmg-physical-quality-decision-ai: Detect physical objects as oriented boxes, judge...](https://github.com/hyundaimotorgroup/hmg-physical-quality-decision-ai)

Detect physical objects as oriented boxes, judge GOOD/BAD, with an uncertainty-gated reference-bank harness. Weld inspection is the first domain.

If you work on industrial vision or retrieval-based classification, what would you test first?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/open-source-visual-quality-inspection-with-entropy-gated-knn-refinement/191257)
