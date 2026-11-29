---
title: "JSON 与衍生格式"
source: "浮之静"
category: "综合"
score: 63
published: "2026-11-29T12:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492851&idx=1&sn=d1194440d01f457eb4aa90fa99beb698"
tags: ["JSON", "JSONL", "JSON Schema"]
---

# JSON 与衍生格式

科普JSON及JSONC、JSON5、JSONL、BSON等衍生格式在配置文件、日志记录、工具调用与数据校验中的用途。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492851&idx=1&sn=d1194440d01f457eb4aa90fa99beb698)

## 内容

原创 lencx 2026-11-29 12:15 上海

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=878861a7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FoghJwiaPb1CsxcbO5MZOwDR7OEea1kK1UIvZwCmew5vXvam3JZicVaiaXkuUpaVnk1RibRRdCliactpxibdFT4NiafkCnUZkpMkXFDicPY7AXq0tTF8%2F0%3Fwx_fmt%3Djpeg)

无聊冷知识

**![JSON 彩铅卡通封面](https://wechat2rss.bestblogs.dev/img-proxy/?k=a53d9c59&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoghJwiaPb1CshcD3DO8SicYYicicmpWZ3dezkgQyHia7YyGf2B35jjo8iaf8QUia5yWesWh1ibo5LeZ4p7FuuUh8RgpuzwOkUTm06S5tFSl3vWydAsY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**JSON**[1] 最初是用于浏览器和服务器之间交换数据。Douglas Crockford[2] 一开始保留了注释，后来发现有人往注释里塞解析指令。有的程序照着执行，有的直接跳过，同一份数据就可能读出两套结果。Crockford 干脆移除了注释，也让各语言的解析器更容易实现。今天在字符串外写下 `//`，标准 JSON 解析器读到第一个 `/` 就会报错。

用得多了，JSON 也经常被拿来写配置。记下「超时 30 秒」很容易，要说明为什么选了 30 秒，一句注释就很有用。VS Code 的 `settings.json` 用的是 **JSONC**[3]，TypeScript 的 `tsconfig.json` 也允许写注释。末尾能否留逗号，则取决于具体工具。想写得更顺手，**JSON5**[4] 允许像 `port` 这样的键名省掉引号，字符串可以用单引号，也可以用反斜杠续行。**Hjson**[5] 在一些地方连引号和逗号都能省，用换行分隔条目。等配置分散到多个文件，**HOCON**[6] 还能将它们组合起来，并引用已定义的值。

项目上线后，JSON 又常被用来记日志。标准 JSON 的顶层可以是任意合法的 JSON 值，一份文档可以是对象或数组，也可以只有一个 `42` 或 `null`。遇上几 GB 的大数组，流式解析器也能逐个读取元素。日志还在不断增加时，**JSONL**[7] 和 **NDJSON**[8] 把每个值放在单独一行，写时往末尾追加，读时逐条处理。JSON Lines 建议最后一条也加换行，NDJSON 要求每条都以换行收尾。如果单条记录需要跨多行，还有 JSON Text Sequences，用专门的分隔符标出每条记录的起点。

这两种用法在 AI 应用里也很常见。批量跑一组模型请求，可以用 JSONL 保存结果，每行记下一个请求的编号和对应的回答或报错，之后方便回看和评测。助手在回答时如果要通过 MCP 调用工具，就会用到 **JSON-RPC 2.0**[9]。比如要查一份文档，客户端会发一条 `tools/call` 请求，写清工具名、参数和请求 `id`。服务端回传同一个 `id`，客户端就能把结果和那次调用对上。

存进数据库时，程序还得记住字段是什么类型。MongoDB 的订单文档里可能有创建时间、`ObjectId` 和二进制数据，这些都能用 **BSON**[10] 编码后存储和传输。导出为文本时，**MongoDB Extended JSON**[11] 会用 `$date`、`$oid` 等字段保留这些类型信息。二进制编码还有其他选择，CBOR 和 MessagePack 都能表示数组和键值映射，UBJSON 则专门为 JSON 数据定义了二进制表示。具体哪种更快、更省空间，要看数据和实现。

有些场景下，接收方还需要理解字段的含义。网页上写着「30 分钟」，搜索引擎得知道这是烹饪时间，**JSON-LD**[12] 可以用共享词汇把这个意思标出来。地图数据也有自己的约定。**GeoJSON**[13] 用 WGS 84 坐标表示点、线和多边形，先写经度，再写纬度。两个区域共用一段边界时，**TopoJSON**[14] 可以把这段坐标存一次，让两边都引用它。

当一份订单在多个系统间流转，约定还会更具体。订单号必须有，可以用 **JSON Schema**[15] 写清校验规则。收货地址变了，可以用 JSON Patch 或 JSON Merge Patch 描述这次更新。为了减少不同解析器对重名字段的处理差异，I-JSON 要求对象里的键名唯一，并统一使用 UTF-8。需要给订单签名时，JCS 可以把 JSON 写成确定的文本，让收发双方基于同样的内容计算签名。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f9a8e58e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoghJwiaPb1Cs63WU17v2N3xm0KsBXCXxvvA3aCROiaS8ty81YnG4myTiaeNdCfdmbibcvr1UsQ0hicLRbzHVkNXm0jwC5Hn07ww5X3xJ0HvP8RwE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### References

[1]

****JSON**:***<https://www.rfc-editor.org/rfc/rfc8259.html>*

[2]

**Douglas Crockford:***<https://www.crockford.com/image/howjsworks.pdf>#page=173*

[3]

****JSONC**:***<https://jsonc.org/>*

[4]

****JSON5**:***<https://spec.json5.org/>*

[5]

****Hjson**:***<https://hjson.github.io/syntax.html>*

[6]

****HOCON**:***<https://github.com/lightbend/config/blob/main/HOCON.md>*

[7]

****JSONL**:***<https://jsonlines.org/>*

[8]

****NDJSON**:***<https://github.com/ndjson/ndjson-spec>*

[9]

****JSON-RPC 2.0**:***<https://www.jsonrpc.org/specification>*

[10]

****BSON**:***<https://bsonspec.org/>*

[11]

****MongoDB Extended JSON**:***<https://www.mongodb.com/docs/manual/reference/mongodb-extended-json/>*

[12]

****JSON-LD**:***<https://www.w3.org/TR/json-ld11/>#the-context*

[13]

****GeoJSON**:***<https://www.rfc-editor.org/rfc/rfc7946.html>*

[14]

****TopoJSON**:***<https://github.com/topojson/topojson-specification>*

[15]

****JSON Schema**:***<https://json-schema.org/overview/what-is-jsonschema>*

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=5997553b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzNjE2NTI3NQ%3D%3D%26mid%3D2247492851%26idx%3D1%26sn%3Dd1194440d01f457eb4aa90fa99beb698)
