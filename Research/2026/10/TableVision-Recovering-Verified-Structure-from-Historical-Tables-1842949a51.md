---
title: "TableVision: Recovering Verified Structure from Historical Tables"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17448"
tags: ["TableVision", "历史表格", "结构恢复"]
---

# TableVision: Recovering Verified Structure from Historical Tables

提出TableVision恢复历史表格结构，在退化1888页面正确归档99.2%数字并通过列和校验。

[阅读原文](https://arxiv.org/abs/2610.17448)

## 内容

arXiv:2610.17448v1 Announce Type: new
Abstract: Gaps, skips, and mistakes are the normal state of a historical register: rows go missing, tables cross page breaks, columns slip under wrong names, and column sums disagree with the corresponding row entries. Readers read digits correctly but lose the table structure. On seven clean panels of election returns, the best open-source reader reproduces 99.0\% of the digits but files only 83.7\% of the figures in the correct cells and gets 11 of 30 columns correct. TableVision treats table structure recovery as the problem. On three degraded 1888 pages, Amazon Textract files only 1 of 1494 figures correctly; TableVision correctly files 99.2\%, and all 51 columns its exact-total check releases are correct. A dynamic program cuts a volume into blocks by how many columns sum to their last line; witnesses read the cells; the gate classifies each column as exactly reconciling, flagged as faithful to a page whose arithmetic is wrong, or withheld. A theory of the sum check says which errors it cannot see and why its optimal block is about $\theta^{-1/2}$ rows at defect rate $\theta$. On 2201 columns of Wisconsin electoral data, the gate accepts 2042, flags 118, and withholds 41; failure rises with column length $R$ as $1-(1-\theta)^R$ at 1.1 defects per 1000 cells in general elections; official returns confirm 933 of 934 testable accepted sums and all 35 testable flagged totals; and the deployment added 491\,359 gated precinct rows to a 9.3-million-row dataset. One implication is that the design of the verification block is critical.
