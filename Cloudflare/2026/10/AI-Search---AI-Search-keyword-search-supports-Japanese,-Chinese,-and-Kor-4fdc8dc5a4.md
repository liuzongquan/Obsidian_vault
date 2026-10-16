---
title: "AI Search - AI Search keyword search supports Japanese, Chinese, and Korean queries"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 72
published: "2026-10-16T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-16-cjk-keyword-search/"
tags: ["AI Search", "trigram", "中日韩查询"]
---

# AI Search - AI Search keyword search supports Japanese, Chinese, and Korean queries

Cloudflare AI Search 关键词搜索的 trigram 分词器现支持中日韩查询，此前无空格查询会被当作精确短语。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-16-cjk-keyword-search/)

## 内容

[AI Search](https://developers.cloudflare.com/ai-search/) keyword search with the `trigram` tokenizer now matches Japanese, Chinese, and Korean queries, including full natural-language questions such as `経費精算の締め日はいつですか？`. Previously, a query without spaces was treated as a single exact phrase and usually returned no keyword results.

The `porter` tokenizer does not work well for these languages. If your content is in Japanese, Chinese, or Korean, set `keyword_tokenizer` to `trigram`. Changing the tokenizer triggers a full reindex.

Refer to [Keyword search](https://developers.cloudflare.com/ai-search/configuration/indexing/keyword-search/#keyword-tokenizer) for tokenizer details.
