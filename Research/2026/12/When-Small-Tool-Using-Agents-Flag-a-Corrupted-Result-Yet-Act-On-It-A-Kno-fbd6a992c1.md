---
title: "When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It:A Knowledge--Action Gap on Tabular and SQL Tools"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04866"
tags: ["知识-行动鸿沟", "表格QA", "SQL调用"]
---

# When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It:A Knowledge--Action Gap on Tabular and SQL Tools

研究发现小模型智能体标记工具结果被污染后仍照常使用，12个模型与数据集组合中11个显著。

[阅读原文](https://arxiv.org/abs/2612.04866)

## 内容

arXiv:2612.04866v1 Announce Type: new
Abstract: Small ($\leq$8B) language-model agents are cheap enough to run as the execution layer of data pipelines, calling SQL engines, table readers, and calculators. What happens when a tool lies to them? We study one specific failure: the agent \emph{says} the result is corrupted, then uses it anyway. A corrupted-tool-result harness injects three corruption types (\textsc{fabricated\\_success}, \textsc{wrong\\_cell}, \textsc{plausible\\_stale}) into otherwise faithful tool outputs; a paired design elicits, on the same item, a verbalized trust judgment and a task continuation, and measures the conditioned acceptance $A\_{\mathrm{cond}}=P(\text{act}\mid\text{correct flag})$. The primary test is a one-sample exact binomial against a pre-registered margin $\delta{=}0.10$, Holm-corrected over $12$ model$\times$dataset cells. Eleven of twelve cells reject (four models, three task families, pool $n{=}6073$). The gap is largest on table-QA (databench), present on text-to-SQL after judge correction, and absent on arithmetic (gsm8k)---a contrast that an independent LLM judge confirms is not a parsing artifact. It is separable from sycophancy and from miscalibration, shrinks but does not vanish with scale, and the corruption signal the model ignores stays linearly decodable from its residual stream under item-grouped cross-validation (gap-subset AUROC $0.939$--$0.957$, $+0.096$ over a difficulty-matched control). The models know. They act anyway.
