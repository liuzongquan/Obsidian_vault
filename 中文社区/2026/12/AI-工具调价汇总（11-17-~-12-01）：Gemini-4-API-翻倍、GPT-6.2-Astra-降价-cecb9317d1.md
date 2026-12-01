---
title: "AI 工具调价汇总（11-17 ~ 12-01）：Gemini 4 API 翻倍、GPT-6.2 Astra 降价"
source: "V2EX · OpenAI"
category: "中文社区"
score: 65
published: "2026-12-01T22:21:23+08:00"
link: "https://www.v2ex.com/t/1261391#reply0"
tags: ["Gemini 4 涨价", "GPT-6.2 Astra", "API定价"]
---

# AI 工具调价汇总（11-17 ~ 12-01）：Gemini 4 API 翻倍、GPT-6.2 Astra 降价

V2EX 用户整理 11 月 17 日至 12 月 1 日官方价格变化：Gemini 4 两款模型 API 单价翻倍，GPT-6.2 Astra 降价。

[阅读原文](https://www.v2ex.com/t/1261391#reply0)

## 内容

最近 AI 工具的价格和额度规则变得很勤，我把 11 月 17 日到 12 月 1 日官方公布的变化整理了一下，只收官方页面上能查到的，每条都附了来源链接。由 AI 辅助查资料和起草，我逐条看过来源后发出来。

口径：金额是美元官方标价，不含税；API 单价单位是「美元 / 100 万 tokens」；月成本示例统一按「每天输入 100 万、输出 20 万 tokens，30 天」算，实际以你自己的用量为准。

## 1. Gemini 4 Argon、Gemini 4 Carbon 的 API 单价翻倍（已生效，12 月 1 日）

**变了什么：** 从 12 月 1 日起，两款模型 Standard、Batch、Flex、Priority 四个计费层的 token 单价都涨了 100%：

| 计费层 | 输入 | 输出（含 thinking） | 缓存输入 |
| --- | --- | --- | --- |
| Standard | $2.00 → $4.00 | $10.00 → $20.00 | $0.10 → $0.20 |
| Batch | $1.00 → $2.00 | $5.00 → $10.00 | $0.05 → $0.10 |
| Flex | $1.00 → $2.00 | $5.00 → $10.00 | $0.05 → $0.10 |
| Priority | $3.60 → $7.20 | $18.00 → $36.00 | $0.18 → $0.36 |

Gemini 4 Carbon 的旧价是 11 月 10 日正式发布时说明的首发价，有效到 11 月 30 日。

GitHub Copilot 按 AI Credits 计费的用户也受影响：Copilot 定价表的脚注写明，Gemini 4 Carbon 从 12 月 1 日起按输入 $4.00、缓存输入 $0.20、输出 $20.00 计，此前促销价是 $2.00 / $0.10 / $10.00。

**对谁影响多大：**

* 直接调用这两款模型 API 的开发者，按示例用量：Standard 层 $120/月 → **$240/月**，Batch 层 $60/月 → **$120/月**。
* Copilot 里用 AI Credits 计费的用户：同样的 tokens 用量，Gemini 4 Carbon 消耗的额度变成原来的两倍。订阅月费不变；还在用旧的按请求计费的部分 Pro / Pro+ 年付用户另有倍率规则，不适用这个算法。

**来源：**

* [Gemini API 定价页 · Gemini 4 Argon](https://aistudio.google.com/docs/pricing#gemini-4-argon)、[Gemini 4 Carbon](https://aistudio.google.com/docs/pricing#gemini-4-carbon)（原文："$2.00 through November 30, 2026. $4.00 starting December 1, 2026."）
* [Gemini API 更新日志 · 2026-11-10](https://aistudio.google.com/docs/changelog#11-10-2026)
* [GitHub Copilot 模型与价格](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)（页脚注释）

---

## 2. GPT-6.2 Astra 上线，API 单价比 GPT-6 Astra 低（已生效，11 月 17 日）

**变了什么：** OpenAI 发布 GPT-6.2 Astra 和 GPT-6.2 Sol，API 同时开放。API Standard 单价（单次请求输入不超过 272K tokens 时）：

| 模型 | 输入 | 缓存输入 | 输出 |
| --- | --- | --- | --- |
| GPT-6 Astra（上一代） | $10.00 | $1.00 | $50.00 |
| **GPT-6.2 Astra** | **$8.00**（-20%） | **$0.40**（-60%） | **$40.00**（-20%） |
| GPT-6.2 Sol | $2.00 | $0.10 | $10.00（与 GPT-6.1 Sol 相同） |

在 ChatGPT 这边，公告写的是 Plus、Pro、Enterprise、Edu 用户可以在 **Work 和 Codex** 里使用（Enterprise 和 Edu 要管理员先开启）；Business 帮助中心也写了可以在 Work 和 Codex 里选这两个模型，具体看席位和工作区权限。

**两种更便宜的异步方式：**

* **Batch API：** GPT-6.2 Astra 的 Batch 单价是 Standard 的一半（输入 $4.00、输出 $20.00）。
* **后台任务折扣（新增，公测）：** 用 Responses API 的后台模式跑符合条件的请求，允许 2 小时内完成的比 Standard 便宜 30%，允许 8 小时内完成的便宜 40%。新模型不再支持 Flex。

两种方式的接口和适用场景不同，选之前看官方说明。

**对谁影响多大：** 还在用 GPT-6 Astra 的 API 开发者，按示例用量：$600/月 → **$480/月**，省 $120。全部请求都能走 Batch 的话是 $240/月，走 8 小时后台任务是 $288/月，2 小时是 $336/月。

**来源：**

* [OpenAI：Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/)（Pricing and availability 一节）
* [OpenAI API 更新日志 · Nov 17](https://developers.openai.com/api/docs/changelog)
* [OpenAI API 定价页](https://developers.openai.com/api/docs/pricing)（原文："Short context: ≤272K input tokens."）
* [后台模式说明](https://developers.openai.com/api/docs/guides/background)
* [ChatGPT Business 模型与额度](https://help.openai.com/en/articles/12003714-chatgpt-business-models-and-limits)

---

## 3. Claude Opus 4.8 的 fast 模式下线（已生效，11 月 30 日）

**变了什么：** Anthropic 10 月 30 日预告，11 月 30 日正式移除 Claude Opus 4.8 的 fast 模式。Opus 4.8 本身还能用，只是不能再用 fast 模式：

* 继续给 `claude-opus-4-8` 传 `speed: "fast"`，请求会报错；
* 想留在 Opus 4.8：把 `speed` 参数去掉，用标准模式；
* 想继续用 fast 模式：官方建议迁移到 Claude Opus 5.5，保留 `speed: "fast"`。

GitHub Copilot 同日在所有入口下线了 Claude Opus 4.8 (fast) 这个选项，建议改选最新的 Claude Opus 模型。

**对谁影响多大：** 在 API 或 Copilot 里用 Opus 4.8 fast 模式的人，要改代码或改选模型。现行单价：

| 模型和模式 | 输入 | 输出 |
| --- | --- | --- |
| Opus 5.5 标准模式 | $4 | $20 |
| Opus 5.5 fast 模式 | $8 | $40 |

按示例用量，换到 Opus 5.5 fast 是 $480/月，换到 Opus 5.5 标准模式是 $240/月。

**Opus 4.8 fast 原来的价格我们没查到。** 官方现在的 fast 模式价格表只列 Fable 5.2、Mythos 5.2、Opus 5.5、Opus 5，没有 Opus 4.8；更新日志也没写它的价格。所以**算不出换模型前后差多少**，如果你有旧账单可以自己对比。

**来源：**

* [Claude API 发布说明](https://platform.claude.com/docs/en/release-notes/overview)（11-30 条目："Claude Opus 4.8 itself remains available. To stay on it, remove `speed` from your requests to that model."）
* [Claude API 定价页 · Fast mode pricing](https://platform.claude.com/docs/en/about-claude/pricing)
* [GitHub Changelog · 2026-11-30](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026)

---

## 4. GitHub Copilot 代码审查默认改由组织付费（待生效，12 月 30 日；11 月 25 日公告）

**变了什么：** Copilot Business 和 Enterprise 里，如果组织**还没有指定过**代码审查（code review）的付费方：

* 以前：持有 Copilot 许可证的成员做代码审查，默认从成员自己的额度里扣；
* 12 月 30 日起：默认记到**仓库所属的组织**账上。

以下情况不受影响，继续由成员承担：已经明确选了 Member 的；组织没开 AI Credits 付费用量、有计费锁定或没有可计费客户的。

**对谁影响多大：** 符合条件、又没指定过付费方的组织，AI Credits 支出**可能**增加（GitHub 原话也是「可能」）。多出多少取决于团队的代码审查用量，公告没有估算；1 AI Credit = $0.01。想保持原样，在企业或组织的 Copilot 策略里提前选 Member。

**来源：**

* [GitHub Changelog · 2026-11-25](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization)（原文："those reviews will be billed to your organization starting December 30, 2026."）
* [Copilot 套餐页](https://github.com/features/copilot/plans)（"1 AI credit = $0.01 USD"）

---

## 5. ChatGPT Business 新工作区：Work 和 Codex 周额度翻倍（限时，到 12 月 31 日）

**变了什么：** 11 月 23 日至 12 月 7 日之间**新建**的 ChatGPT Business 工作区，符合条件的 Standard 和 Premium 席位到 12 月 31 日都能拿到 **Work 和 Codex 的双倍每周套餐内用量**。注意几个限制：

* 翻倍的只是 Work 和 Codex 的**每周**额度，Standard 席位的 5 小时限制照旧；
* 已有的工作区、重新激活的工作区，加席位或续费时还是原来的周额度；
* 到 12 月 31 日前，Work 和 Codex 里支持的模型用 fast 模式，按 Standard 速度的消耗率扣额度或工作区 Credits。不是免费无限用，只是不再多扣。

ChatGPT 定价页的横幅写的是「2x included usage」，没有写这些限制，以帮助中心为准。

**席位价格（没变）：**

| 席位 | 月付 / 人 / 月 | 年付折合 / 人 / 月 |
| --- | --- | --- |
| Standard | $25 | $20 |
| Premium | $125 | $100 |

两种席位可以混着买。起步人数两处官方说法不一致：帮助中心写 1 个付费席位就能开新工作区，定价页 FAQ 写 2 人起。

**对谁影响多大：** 正在考虑开 Business 的团队。以 5 个 Standard 月付席位为例，订阅费 $125/月不变；如果符合条件、并且真的用满了双倍周额度，12 月里每单位套餐额度的成本理论上降一半。实际省多少要看用量，以及 5 小时限制会不会先卡住。1 月起恢复正常。

**来源：**

* [ChatGPT Business 开通说明](https://help.openai.com/en/articles/8980713-sign-up-for-chatgpt-business)（原文："Create a ChatGPT Business workspace from November 23 through December 7, 2026, to get double the weekly included usage…"）
* [ChatGPT Business 模型与额度](https://help.openai.com/en/articles/12003714-chatgpt-business-models-and-limits)（原文："Standard's five-hour limit still applies."）
* [ChatGPT Business 账单和席位](https://help.openai.com/en/articles/8792536-managing-billing-and-seats-in-chatgpt-business)
* [ChatGPT 定价页](https://chatgpt.com/pricing)

---

## 接下来要盯的

| 日期 | 事项 | 来源 |
| --- | --- | --- |
| 12-14 | GitHub Copilot 下线 6 个模型，官方建议的替代：Claude Fable 5 → Fable 5.2；Claude Haiku 4.5 → Haiku 5.5（年付个人订阅保留 Haiku 4.5）；Gemini 3.8 Flash → Gemini 4 Hydrogen；Gemini 4 Argon → Gemini 4 Carbon；Grok 4.6 → Grok 4.7；Kimi K3 → 待公布 | [GitHub Changelog · 11-13](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december) |
| 12-18 | GitHub Copilot 下线 MAI-Code-1.1-Flash，换成 MAI Code 2 Flash | [GitHub Changelog · 11-17](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december) |
| 12-31 | GitHub Copilot 付费套餐使用 Copilot Fusion 的模型费用打 7 折，到期结束 | [Copilot 个人计费说明](https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing) |

## 本周查过、但没写成条目的

* **Gemini 2.5 Pro、2.5 Flash 自动转到新模型（已生效，12 月 1 日；11 月 2 日公告）：** 2.5 Pro 的请求转到 Gemini 3.8 Flash，2.5 Flash 转到 Gemini 3.5 Flash-Lite，都按新模型的价格计费，接口也有兼容性变化。价格影响下期再算。[Gemini API 更新日志 · 11-02](https://aistudio.google.com/docs/changelog#11-02-2026)
* **Cursor 更名为 Grok Build（11 月 30 日公告）：** Cursor 官方论坛和 Grok 官网同日发了公告，[cursor.com](http://cursor.com) 首页标题现在是「Cursor is now Grok Build.」，[cursor.com/pricing](http://cursor.com/pricing) 会跳转到 [grok.com/pricing](http://grok.com/pricing) 。公告说 IDE、agent 会话和第三方模型照常可用，但**没有提现有订阅的价格、额度和续费怎么处理**，我们暂不计算成本影响。[Cursor 论坛公告](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)、[Grok 公告](https://grok.com/news/cursor-is-now-grok-build)
* **Claude 订阅：** 我们查阅的官方页面里，没看到 11 月 17 日以来明确公布的订阅价格或额度调整。Fable 5.2 的首发优惠周（11 月 9 日至 16 日）已经结束。[Claude 定价页](https://claude.com/pricing)、[Claude 发布说明](https://support.claude.com/en/articles/12138966-release-notes)、[Fable 5.2 首发优惠说明](https://support.claude.com/en/articles/17506494-claude-fable-5-2-launch-offers)
* **Windsurf：** [windsurf.com](http://windsurf.com) 的定价页和更新日志现在分别跳转到 [devin.ai/pricing](http://devin.ai/pricing) 和 [docs.devin.ai/desktop/changelog](http://docs.devin.ai/desktop/changelog) 。跳转后的更新日志里，11 月 17 日以来没有价格或额度条目；旧 Windsurf 套餐的价格和额度有没有变，我们还没核实。[Devin 定价页](https://devin.ai/pricing)、[Devin Desktop（Windsurf）更新日志](https://docs.devin.ai/desktop/changelog)

---

*以上内容只整理官方公开信息，不构成购买建议。价格随时会变，付费前请以官方页面为准。*

想听听大家的意见：

1. 这种汇总对你有用吗？
2. 你最想跟踪哪几家（ChatGPT、Claude、Cursor、Copilot、Gemini……）？
3. 你更关心订阅额度，还是 API 单价？

如果有写错的地方，欢迎直接指出，我会在楼里更正。
