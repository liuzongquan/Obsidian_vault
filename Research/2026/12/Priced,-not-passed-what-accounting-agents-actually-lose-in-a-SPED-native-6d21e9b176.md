---
title: "Priced, not passed: what accounting agents actually lose in a SPED-native audit environment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41804"
tags: ["SPED", "会计智能体", "经济损失"]
---

# Priced, not passed: what accounting agents actually lose in a SPED-native audit environment

构建巴西SPED原生审计环境，按法定损失评估会计智能体，未发现智能体优于强确定性自动化。

[阅读原文](https://arxiv.org/abs/2611.41804)

## 内容

arXiv:2611.41804v1 Announce Type: new
Abstract: Agent evaluations usually score tasks as passed or failed, while economic errors are priced asymmetrically in currency. malha generates a synthetic Brazilian company's complete fiscal year---NF-e XMLs, double-entry journal, trial balances, rendered scanned source documents, and statutory ECD and EFD-Contribui\c{c}\~oes filings---injects defects from a frozen taxonomy, re-derives downstream artifacts for consistency, and prices an agent's audit in expected statutory loss under Lei 8.218/1991. The oracle recomputes artifact evidence rather than trusting agent output. Three studies are reported. v1 rows are exploratory because the pre-correction filesystem exposed defect metadata in world.json. In corrected v2/v2.1, deterministic-first architecture, a read-only SQL index, a fail-closed ledger, and scan pixels improve hybrid agents over the original malha\_rules floor, but a stronger deterministic floor, ocr\_rules\_book4, remains cheaper than every measured agent. v2.2 regenerates the pool with a defect-independent scan inventory, adds stateless transcription floors and a rules-plus-agent hybrid, and is explicitly exploratory because its oracle guard failed even though every registered cell completed. On that pool, earlier scan claims did not replicate, the hybrid's apparent mean advantage is fragile and driven by many false positives, and a VLM-transcriber-plus-rules pipeline is cheaper than the hybrid. On a subtle-wording slice, the registered H5 contrast favors the text agent, but the margin is dominated by one delivery-stamp date-format class rather than semantic wording; without that class the contrast is not resolved. Overall, malha does not show agents exceeding strong deterministic automation. Separate 8B SFT/GRPO results are diagnostic only.
