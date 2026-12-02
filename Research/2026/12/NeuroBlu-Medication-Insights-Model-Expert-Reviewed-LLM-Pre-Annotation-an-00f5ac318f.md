---
title: "NeuroBlu Medication Insights Model: Expert-Reviewed LLM Pre-Annotation and Quantization for Efficient Medication Extraction from Clinical Notes"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01198"
tags: ["MedGemma", "药物抽取", "FP8量化"]
---

# NeuroBlu Medication Insights Model: Expert-Reviewed LLM Pre-Annotation and Quantization for Efficient Medication Extraction from Clinical Notes

MedGemma-27B微调抽取精神科药物信息，专家审核预标注与FP8量化保持质量并提升吞吐。

[阅读原文](https://arxiv.org/abs/2612.01198)

## 内容

arXiv:2612.01198v1 Announce Type: new
Abstract: Medication information in psychiatric records, such as dose changes, reasons for change and side effects, is documented as free text. Fine-tuned language models can extract it, but expert or clinician annotation time and the cost of serving 27B-parameter models limit their use. We tested whether (1) training on expert-reviewed LLM pre-annotations matches manual annotation at equal size, (2) more hybrid data improves extraction, and (3) FP8 and NVFP4 quantization preserve quality within a prespecified margin. The NeuroBlu medication insights model is MedGemma-27B fine-tuned with the same recipe on Gold (522 manually annotated notes), Hybrid (522 notes, few-shot LLM pre-annotation with expert review) and Gold+Hybrid (2,571 notes). We compared F1 with paired bootstrap confidence intervals over notes on a 256-note Gold test set, and BF16, FP8 and NVFP4 versions of Gold+Hybrid on 1,133 test notes, with non-inferiority tested at a 3-point F1 margin. Hybrid-only matched Gold-only for drug F1 (0.875 vs 0.869; +0.6, 95% CI -2.4 to +3.9) and was superior for changed drug status (+18.2, CI +10.8 to +25.5) and change reasons (+22.3, CI +13.8 to +30.5). Annotating 2,926 Hybrid notes took as long as 778 Gold notes (3.8 times the throughput). Gold+Hybrid (drug F1 0.912) beat Gold-only on seven of eight fields. FP8 and NVFP4 cut model size from 50.31 GB to 27.03 and 16.62 GB and raised throughput 1.5 and 2.1 times. FP8 was non-inferior to BF16 on seven of eight fields; NVFP4 on four. Expert-reviewed LLM pre-annotation matched manual annotation at equal size, improved context-dependent fields and sped annotation. More data improved the extraction fields but not changed drug status or change reasons beyond Hybrid-only. FP8 preserved quality within the margin, whereas NVFP4 lost accuracy on change reasons. The main limitation is the small Gold test set (256 notes); larger independent sets are needed.
