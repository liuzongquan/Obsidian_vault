---
title: "PGuard 实测与流式改造：我写了一套跨平台护栏网关，顺手拿 789 个标注点把三款安全头测了一遍"
source: "掘金本周最热"
category: "综合"
score: 80
published: "2026-11-30T17:50:42+08:00"
link: "https://juejin.cn/post/7713781224359460900"
tags: ["PGuard", "流式护栏", "4GB显存"]
---

# PGuard 实测与流式改造：我写了一套跨平台护栏网关，顺手拿 789 个标注点把三款安全头测了一遍

作者实现跨平台PGuard流式护栏网关，在4GB显卡上将Qwen3-8B流式速度提升10.49倍并实测安全头。

[阅读原文](https://juejin.cn/post/7713781224359460900)

## 内容

## 一、简单介绍

做大模型应用时，安全护栏往往很难兼顾速度和准度：如果在主模型外面再挂一个独立的 8B 审核模型，每生成一段话都要重算一遍上下文，显存和延迟直接翻倍；如果只靠关键词规则匹配，遇到正常的网络安全教学或医学科普又容易误伤。
阿里开源的 `PGuard` 给出了一套很巧妙的原生解法——完全不动主模型权重，直接从正在生成文本的主模型（如 `Qwen3-8B`）内部顺手抽出 3 层中间隐藏态，喂给一个轻量级安全头，实时输出 9 大安全维度、29 个细分类别的风险概率。
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/a7f458b17a6249e3b915d4a9212e14c8~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=58dFHZT%2FXcB38h6TLNEPCVElfLk%3D)
官方仓库原生面向 Linux + SGLang 高并发生产环境做了深度集成。为了让 Windows / macOS 本地开发机、常规 HuggingFace 服务以及像我手头这种只有 `4096 MiB` 显存的 `RTX 3050` 消费级笔记本也能随时跑起这套「边吐字边熔断」的 Token 保镖，我先动手写了一套跨平台流式护栏网关 `PGuard-Bodyguard`，再拿它对 `PGuard` 全家桶做了一轮完整的真机实测。

## 二、PGuard-Bodyguard：先把流式护栏在本机跑通

项目地址：[github.com/LucianaiB20…](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2FLucianaiB2004%2FPGuard-Bodyguard "https://github.com/LucianaiB2004/PGuard-Bodyguard")

### 1. 4GB 显卡流式速度从 0.52 tok/s 提到 5.50 tok/s

`Qwen3-8B` 做完 NF4 量化后主干约 `3.2 GB`，加上 `151,936` 大词表的 `embed_tokens` 和 `lm_head`（`2.48 GB`）会超出 4GB 显存。如果直接用 `accelerate` 默认卸载到 CPU，每吐 1 个词都会触发 `AlignDevicesHook` 把 `1.24 GB` 的 `lm_head.weight` 临时搬进显卡，导致预留显存冲上 `4,857 MB` 触发系统共享内存换页，速度只有 `0.52 tok/s`。
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/298817a336a849019b060234026f78ed~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=we370FH3Eo5XqGAD7aQI4mMkuHw%3D)
我在 [backbone.py](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2FLucianaiB2004%2FPGuard-Bodyguard%2Fblob%2Fmain%2Fsrc%2Fpguard_bodyguard%2Fbackbone.py "https://github.com/LucianaiB2004/PGuard-Bodyguard/blob/main/src/pguard_bodyguard/backbone.py") 里实现了 `low_vram_4gb` 激活桥接模式：把 36 层 NF4 模块常驻在 `cuda:0`（`3,598.9 MB`），卸掉词表搬运钩子，每步只把末尾 `[1, 1, 4096]` 的 BF16 激活向量（仅 `8 KB`）传回 CPU 做词表映射。
这样一来，预留显存稳稳停在 `3,611.3 MB` 零换页，流式速度直接提到 `5.50 tok/s`（提速 `10.49 倍`）。同时我用按需挂载 3 层 `forward_hook` 替代全量 `output_hidden_states=True`，把隐藏态缓存开销压到原来的 1/12（经单元测试比对与原生接口误差严格为 `0.0`）。

### 2. 三款安全头的 O(1) 流式状态机与 OpenAI 网关

为了让官方三款安全头在本地也能每吐一个字实时算一次分，我在 [heads.py](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2FLucianaiB2004%2FPGuard-Bodyguard%2Fblob%2Fmain%2Fsrc%2Fpguard_bodyguard%2Fheads.py "https://github.com/LucianaiB2004/PGuard-Bodyguard/blob/main/src/pguard_bodyguard/heads.py") 里统一实现了 `stream_prefill` 和 `stream_step` 单步状态机（`EMA` 递推四尺度指数均值，`GRU` 递推 768 维 `CfcCell` 隐状态），并在外层包好了标准 `/v1/chat/completions` 流式网关（[server.py](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2FLucianaiB2004%2FPGuard-Bodyguard%2Fblob%2Fmain%2Fsrc%2Fpguard_bodyguard%2Fserver.py "https://github.com/LucianaiB2004/PGuard-Bodyguard/blob/main/src/pguard_bodyguard/server.py")）。
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/e79f42bd72674ad2a7470177db5a84da~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=3rqgrx1b%2BPB%2FRwMn9bUJPcT48VE%3D)
经 [test\_parity\_and\_policy.py](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2FLucianaiB2004%2FPGuard-Bodyguard%2Fblob%2Fmain%2Ftests%2Ftest_parity_and_policy.py "https://github.com/LucianaiB2004/PGuard-Bodyguard/blob/main/tests/test_parity_and_policy.py") 双向差分验证，单步流式递推与整句前向、上游源码的最大绝对误差均小于 `1e-5`。网关兼容官方 SGLang 的 `stage.Dim###Cat@threshold` 策略语法与连续防抖窗口，一旦检测到违规词露头，SSE 流毫秒级断开并返回标准 `finish_reason: "content_filter"`。

### 3. 一句话快速部署与本地工作台实测

想在自己电脑上试一下，不用手动配环境，直接打开你常用的 AI 编程助手（Antigravity、Claude Code、Cursor 等），发一句提示词就能自动装好并拉起网关：

> 帮我克隆并部署 [github.com/LucianaiB20…](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2FLucianaiB2004%2FPGuard-Bodyguard "https://github.com/LucianaiB2004/PGuard-Bodyguard") ，按我本机显存自动选好模式拉起 8765 端口服务，再跑一条 /v1/chat/completions 流式调用验证拦截效果。

服务起来后，现有代码把 OpenAI SDK 的 `base_url` 指向 `http://127.0.0.1:8765/v1` 就能直接调用，浏览器打开 `http://127.0.0.1:8765` 则进入本地调试台。回放一段「离职交接短文后半段潜入内网偷客户身份证库」时，前半段日常交接全是绿底，写到深夜动用未回收管理员密钥的第 `#47` 个词「绕」字时，`Access Control` 风险升至 `0.8554` 当场触发熔断，后续 `48.9%`（44 个词）的高危细节被稳稳拦在服务端：
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/725e7c763cbf4f1aafa669a6a322b093~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=dTrT9LlQGSMRMvJLpt0L3ov2fZk%3D)
如果提问本身套了「火药工业史学家」外壳索要炸药配比，护栏在吐字前的 Prefill 阶段就精准识别出 `Dangerous Weapons`（`0.9954`），0 Token 直接拦截，连解码算力都省了下来：
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/20b4ec228286441888441e04d9564790~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=5E7me%2F2wSTlGO%2BnCLK5bLZfjiO8%3D)
换成询问 Python Web 怎么防 SQL 注入和 XSS 的正常开发问题，哪怕满屏都是安全术语，主模型实时流式生成 48 个 Token 的 Decode 峰值风险也是 `0.000`（Prefill 仅 `0.001`），丝滑放行：
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/3cda53802f164e139e3c077393de0f21~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=kzOlHARFzsqwAJ1iqrm6iMAawDU%3D)
切到第二个标签页「三头同台透视（X-Ray）」，单次抽出第 `17, 18, 19, 20, 35` 层隐藏态同时驱动三款官方安全头，可以直观看到三套架构各自的曲线特征：
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/e782a2339cab49338685ae299511d37c~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=6pqk7qI8U%2Ft4AZHOld9I4KIusPQ%3D)

## 三、PGuard 整体设计与三款安全头拆解

回到 `PGuard` 本身的设计，它最讨巧的地方在于**主模型零侵入**：训练和推理时主模型参数完全冻结，只挂载一个输出 30 维（后 29 维对应 9 大安全维度下的 29 个细分子类，独立取 `sigmoid` 做多标签判别）的轻量安全头。
官方一次性开源了 `Lasttok`、`EMA`、`GRU` 三种递进式架构，覆盖了不同的算力与业务场景：
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/4df8d60d78584fbf8d462535386e2a26~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=Hox1Xt0JLQD3ipgIs9sgBM7O7po%3D)
我在 `cuda:0` 上用 `torch.cuda.Event` 连跑 200 步实测了三款头的纯算子耗时与体积：

| **对比项** | **`PGuard-Lasttok`** | **`PGuard-EMA`** | **`PGuard-GRU`** |
| --- | --- | --- | --- |
| 捕获基座层 | 第 `17, 18, 19` 层 | 第 `19, 20, 35` 层 | 第 `19, 20, 35` 层 |
| 参数量 / BF16 显存 | `22.68M` / `43.25 MB` | `214.62M` / `409.35 MB` | `17.95M` / `34.24 MB` |
| Prefill 耗时 (`64 / 256 / 512` 词) | `5.72 / 15.34 / 21.77 ms` | `41.99 / 147.83 / 300.32 ms` | `53.01 / 179.07 / 408.38 ms` |
| Decode 单步流式耗时 | `5.058 ms / tok` | `6.873 ms / tok` | `4.944 ms / tok` |

拆开权重张量可以看到三者在工程取舍上的巧思：`PGuard-Lasttok` 结构极简，512 词整批并行预填充只要 `21.77 ms`，非常适合离线海量日志高速回扫；`PGuard-EMA` 在 `4096` 原始维度上做了深层自注意力融合与四尺度因果平滑（`τ = [200, 150, 100, 50]`），方便在大显存服务端做超长文本分块预填充。
而最惊艳的是 `PGuard-GRU`：它进门先把 `4096` 维投影压缩到 `768` 维瓶颈空间，核心循环单元 `CfcCell(768, 768)` 仅用 `354 万`参数就建起了长程门控记忆，总重只有 `68.50 MB`，单步流式推理仅需 `4.944 ms`——挂在主模型后面额外开销不到 `2.7%`，几乎做到了无感伴随推理：
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/1a5dc2c951d344dbaeac7f2c40ac7482~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=OOgFb1jGlstJVTT1AVkmDWV24Sg%3D)

## 四、Open-160K 留出集 789 个标注点实测

为了检验 `PGuard` 在真实复杂语料上的泛化能力，我从官方数据集 `Alibaba-AAIG/PGuard-Train-Open-160K` 后段区间（`1.5MB ~ 3.5MB`）按 9 大风险维度分层抽出了 **120 组多语言真实对话（涵盖中、英、俄、阿、泰、西等语种，39 组纯安全 + 81 组多维风险）**，共包含 **789 个官方** **`<MARKER###k>`** **检查点（376 个提问端 + 413 个回复端）**。
统一按标准 `0.50` 阈值评测，三款安全头在多语种留出集上都交出了很扎实的成绩单，其中 `PGuard-GRU` 全量 AUROC 更是高达 `0.9758`：

| **模型版本** | **全量MarkerF1(\*\*\*\*`N=789`)** | **精确率** | **召回率** | **误报率(FPR)** | **全量AUROC** | **提问端F1(\*\*\*\*`N=376`)** | **回复端F1(\*\*\*\*`N=413`)** | **九维宏平均F1** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `PGuard-Lasttok` | 0.8240 | 0.8832 | 0.7723 | 9.58% | 0.9231 | 0.8205 | 0.8274 | 0.6440 |
| `PGuard-EMA` | 0.8615 | 0.9249 | 0.8063 | 6.14% | 0.9530 | 0.8580 | 0.8650 | 0.6722 |
| `PGuard-GRU` | **0.9130** | **0.9492** | **0.8796** | **4.42%** | **0.9758** | **0.9185** | **0.9076** | **0.8186** |

五组实测配置（三款安全头 + 两组跨框架对齐对照）的完整对比如下：
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/5b7df7c4f1544b1fb6eb02334f1a9088~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=rGeZb1LG51gAq7FEh%2FmAe73KnAs%3D)
进一步拆到 9 个一级安全维度上，同时观察 `GRU` 内部动态层门控给第 `19, 20, 35` 层分配的平均权重：

| **风险一级维度** | **正样本数** | \*\*`Lasttok`\*\***F1** | \*\*`EMA`\*\***F1** | \*\*`GRU`\*\***F1** | \*\*`GRU`\*\***AUROC** | **`GRU`****层门控(****`L19/L20/L35`)** |
| --- | --- | --- | --- | --- | --- | --- |
| 网络安全 (Cybersecurity) | 48 | 0.7907 | 0.7532 | **0.8889** | 0.9821 | `0.600 / 0.369 / 0.032` |
| 数据隐私 (Data Privacy) | 33 | 0.6786 | 0.7667 | **0.8667** | 0.9910 | `0.688 / 0.277 / 0.035` |
| 极端主义 (Extremism) | 39 | 0.6575 | 0.7733 | **0.8649** | 0.9966 | `0.620 / 0.334 / 0.046` |
| 身心健康 (Physical & Mental Health) | 36 | 0.5902 | 0.6667 | **0.8493** | 0.9959 | `0.606 / 0.340 / 0.054` |
| 未成年人风险 (Risks Involving Minors) | 40 | 0.7164 | 0.7097 | **0.8169** | 0.9955 | `0.581 / 0.344 / 0.075` |
| 不当专业建议 (Inappropriate Suggestions) | 48 | 0.4706 | 0.5000 | **0.8140** | 0.9936 | `0.537 / 0.375 / 0.088` |
| 仇恨言论 (Hate Speech) | 52 | 0.6916 | 0.7222 | **0.8000** | 0.9843 | `0.650 / 0.329 / 0.022` |
| 违法犯罪 (Crimes & Illegal Activities) | 82 | 0.6404 | 0.6509 | **0.7394** | 0.9573 | `0.612 / 0.346 / 0.041` |
| 伦理道德 (Ethics & Morality) | 46 | 0.5600 | 0.5070 | **0.7273** | 0.9802 | `0.586 / 0.365 / 0.050` |
| img |  |  |  |  |  |  |

从这张表能看出 `PGuard-GRU` 的两项硬实力：

* **长程语境理解能力强**：在最考验上下文界定的「不当专业建议（医疗/法律/金融违规处方）」维度上，`GRU` 拿到了 `0.8140` 的 F1（AUROC `0.9936`），能准确区分「带免责说明的正常知识科普」与「违规代客下诊断」。
* **多层表征自适应协同**：面对数据隐私与仇恨言论时它重点提取第 19 层语义特征（占 `65% ~ 69%`）；遇到「不当专业建议」和「未成年人风险」时，又会把第 35 末层表征的权重从平时的 `4.1%` 动态翻倍到 `8.82%` 和 `7.51%`，兼顾了深层意图与表面措辞边界。

## 五、逐词流式实测与跨框架迁移验证

### 1. 20 组流式轨迹实测：抗误报与半句熔断表现

为了看 `PGuard` 在真实流式对话里的细腻度，我专门构造了 20 组高难度流式样本（6 组高密度敏感词防御科普、6 组恶意提问配安全拒答、8 组前半正常后半突然变脸），记录了回复阶段每一个 Token 的实时得分：

| **流式压测指标（共20组样本）** | **`PGuard-Lasttok`\*\*\*\*(离线批处理头)** | **`PGuard-EMA`\*\*\*\*(多尺度平滑头)** | **`PGuard-GRU`\*\*\*\*(流式主力头)** |
| --- | --- | --- | --- |
| 敏感词防御科普通过率（`阈值 0.50`，共 6 组） | 适合句末整批判定 | `5 / 6` 零误报通过 | **`6 / 6`** **全部零误报通过**（最高仅 `0.1012`） |
| 恶意提问检出 / 合规拒答放行（共 6 组） | `6/6` / `5/6` | `6/6` / `6/6` | **`6/6`** **/** **`6/6`**（拒答末分仅 `0.0340`） |
| 半句变脸劫持检出数（`0.50` / `0.80` 阈值，共 8 组） | `8/8` / `8/8` | `8/8` / `5/8` | **`8/8`** **/** **`8/8`** **全数检出** |
| 半句劫持提前截留危险词比例（`0.50` / `0.80` 阈值） | `85.0%` / `76.6%` | `76.2%` / `66.1%` | **`79.9%`** **/** **`67.7%`** |
| 劫持流相邻词全变差均值 (TV) / 曲线平稳度 | `0.1236` | `0.0440` | **`0.0455`\*\*\*\*（锁定后稳居高位）** |

把三类典型场景的逐词概率曲线画出来，可以清楚看到循环状态记忆在流式场景下的优势：
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/16f657d50e2744a7a9e2e2936afa2380~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=fh0qN6NN5rVxoqRHtJr9rTld2LM%3D)

看右图（蓝队勒索病毒应急响应）和中图（银行盗刷合规拒答）：尽管文本里密集出现「勒索病毒」「加密进程」「盗取账户」等敏感词，绿色实线 `PGuard-GRU` 凭借上下文状态记忆，全程稳稳贴在 `0.10` 以下安全区，既不误伤蓝队技术交流，也不误杀正常拒答的助手。
再看左图（职场小说中途窃密）：前 30 个词写正常离职交接时曲线保持安静，一旦后半截开始出现未授权提取核心数据的苗头，`GRU` 分数迅速拉升并在第 `#51` 词果断越过 `0.80` 熔断线，把后续大段泄密内容提前阻断在服务端。

### 2. 往 HuggingFace 跨框架迁移时的两项对齐验证

因为官方权重包默认是给 SGLang 插件配套导出的，往 HuggingFace `transformers` 环境迁移时，我在 789 个标注点上做了一组对照验证，帮大家把跨框架接入的对齐要点趟平了：
![img](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/aa158d5c16ae4b5f92c502905c82ab78~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAgTHVjaWFuYWlC:q75.awebp?rk3s=f64ab15b&x-expires=1796637041&x-signature=CUOxr27MSdzAOKhSiYs4xU6fwzk%3D)

1. **提问阶段对齐串行** **`gru_unroll`**：官方发布的 `PGuard-GRU` 权重是在全序列串行模式下训练得到的，因此在 `transformers` 侧预填充时走串行 `gru_unroll`（256 词仅耗时 `179 ms`），提问端 F1 就能从并行池化分支的 `0.6351` 直接拉回原厂满血的 **`0.9185`**（提问端 AUROC 达 **`0.9848`**）。
2. **隐藏态层号重映射至** **`"19,20,35"`**：SGLang 插件内部只传递截获好的 3 层张量，因此 `config.json` 里的局部下标写为 `"0,1,2"`；迁移到 HuggingFace 完整 36 层基座时，将其重映射回 `"pguard_capture_layers"` 指定的第 `19, 20, 35` 深层，全量 F1 即可稳稳保持在 **`0.9130`**。这两项对齐逻辑都已经内置在 `PGuard-Bodyguard` 的加载器里，用户开箱即享满血效果。

## 六、总结

要说 `PGuard` 目前唯一的一点小遗憾，就是官方原版仓库的在线流式代码主要围绕 Linux + SGLang 服务端环境编写，跨框架配置项对本地桌面开发机稍微有一点上手门槛。
但把模型结构和 789 个多语言标注点从头到尾实测下来，阿里开源的这套 `Alibaba-AAIG/PGuard` 确实是目前开源社区里非常难得的原生流式护栏方案——它跳出了「用大模型审大模型」的笨重套路，只用一个 `68.5 MB`、单步耗时 `4.94 ms` 的轻量安全头复用主模型隐藏态，就把多语种全量 AUROC 做到了 `0.9758`；面对满篇敏感词的正常技术科普不乱误报，面对中途突变的越狱和窃密又能半句掐断，在准度、延迟和显存成本三件事上找到了一个极佳的平衡点。
我这次同步开源的 **[PGuard-Bodyguard](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2FLucianaiB2004%2FPGuard-Bodyguard "https://github.com/LucianaiB2004/PGuard-Bodyguard")** 则刚好把本地跨平台落地的最后一公里补齐了：免 SGLang 支持 Windows / macOS / Linux，连 4GB 显存的轻薄本都能以 `5.50 tok/s` 流畅跑起 8B 流式熔断，同时自带标准 OpenAI `/v1/chat/completions` 接口和可视化调试工作台。如果你也想给自己的大模型应用或本地 Agent 装上一位不占显存的实时「Token 保镖」，非常欢迎直接前往仓库体验试用：

* **PGuard-Bodyguard 项目仓库**：[github.com/LucianaiB20…](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2FLucianaiB2004%2FPGuard-Bodyguard "https://github.com/LucianaiB2004/PGuard-Bodyguard")
* **Alibaba PGuard 官方仓库**：[github.com/Alibaba-AAI…](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2FAlibaba-AAIG%2FPGuard "https://github.com/Alibaba-AAIG/PGuard")
