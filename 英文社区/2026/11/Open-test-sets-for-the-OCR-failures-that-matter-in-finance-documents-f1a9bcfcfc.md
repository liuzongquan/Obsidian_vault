---
title: "Open test sets for the OCR failures that matter in finance documents"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-25T05:20:49+08:00"
link: "https://discuss.huggingface.co/t/open-test-sets-for-the-ocr-failures-that-matter-in-finance-documents/192504"
tags: ["OCR测试集", "金融文档", "合成数据"]
---

# Open test sets for the OCR failures that matter in finance documents

团队发布13个全合成OCR测试集，覆盖小字号、旋转、印章、扫描劣化等财务文档失败场景。

[阅读原文](https://discuss.huggingface.co/t/open-test-sets-for-the-ocr-failures-that-matter-in-finance-documents/192504)

## 内容

We’ve released 13 small, fully synthetic test sets (CC BY 4.0) built around OCR and extraction failures we keep running into on accounts-payable and finance documents. Because the pages are generated, every label is exact: text, boxes, field values and reading order.

All of them are in this collection: [HyperAPI: Enterprise Document Intelligence - a hyperbots-inc Collection](https://huggingface.co/collections/hyperbots-inc/hyperapi-enterprise-document-intelligence-6af6c8764547d894d4e1a3c4)

Highlights (search for the names under hyperbots-inc on the Hub):

* **synthetic-fine-print**: terms and conditions set at 4 to 6 pt, split by size level, with 392 questions that can only be answered from the fine print
* **synthetic-rotated-text**: pages scanned sideways or upside down, plus vertical text in the margins
* **synthetic-logo-vendor-names**: the issuer’s name appears only inside the logo
* **synthetic-stamped-documents**: PAID / RECEIVED stamps sitting on top of totals and line items
* **synthetic-bad-scans**: blur, noise, skew and compression at three severities
* **synthetic-handwritten-forms**: forms filled in handwriting-style script

The rest cover parsing, extraction, classification, splitting, PII redaction, dense multi-column pages and invoices.

Each set is about 100 pages, so it’s meant for quick diagnostic checks rather than training. Several of these failure modes come from our SAVIOR paper on where OCR breaks on financial documents (arXiv 2611.27319).

Two questions for the forum:

1. Which failure cases are we missing? Cross-page tables and handwritten notes over printed text are next on our list.
2. Is a per-size-level breakdown (like the fine-print set) useful for how you evaluate OCR, or do you mostly look at a single score?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/open-test-sets-for-the-ocr-failures-that-matter-in-finance-documents/192504)
