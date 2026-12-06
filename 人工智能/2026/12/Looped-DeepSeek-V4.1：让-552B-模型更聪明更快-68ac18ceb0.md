---
title: "Looped DeepSeek-V4.1：让 552B 模型更聪明更快"
source: "AINLP"
category: "人工智能"
score: 82
published: "2026-12-06T20:48:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650458279&idx=1&sn=bb9808d044492ba226774bea4f3103a6"
tags: ["DeepSeek-V4.1", "循环适配器", "LiveCodeBench"]
---

# Looped DeepSeek-V4.1：让 552B 模型更聪明更快

开发者给冻结的552B DeepSeek-V4.1中间12层加35M循环适配器，LiveCodeBench准确率提升9.1个百分点，思考token减少27%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650458279&idx=1&sn=bb9808d044492ba226774bea4f3103a6)

## 内容

NLPer 2026-12-06 20:48 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=556b5d3a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQsOstc0fpvk4dpyt4oyvrwWgz2oeibIicZvAICo9UgYSxhg4CEv9CMClSy6UmXSPMwtuoNWTMNlr16TA81opmORwbnsF8Ss5Dk0FrprIaAI18%2F0%3Fwx_fmt%3Djpeg)

552B也能加装思考回路

给千问加上循环深度之后，Jason Titus 又把同样的思路用到了 552B 的 DeepSeek-V4.1-Flash-1017。这次他不仅比较了云端推理，还测试了 1.75-bit 量化模型在 Mac 上的表现。以下是全文翻译。

---

在冻结的 552B DeepSeek-V4.1-Flash 中间 12 层外，加上只有 35M 参数、占比 0.006% 的循环适配器，LiveCodeBench 编码准确率提高 9.1 个百分点，最难题目提高 23.1 个百分点，思考 token 减少 27%；1.75-bit 本地 Mac 推理提高 18.2 个百分点，从 57.6% 回升到 75.8%，追平云端全精度版。

上周我分享了 **Looped Qwen3.8-27B**：让一个冻结的 `27B` 模型的中间层重复运行，既提高了编码准确率，又把 `<think>` token 减少了一半。之后大家问得最多的是：循环是否只对小模型有效？它能不能也提升顶尖的开放前沿模型？

于是，我在 **`DeepSeek-V4.1-Flash-1017`（`552B` MoE）**上做了测试。**全部 `552B` 基础权重保持冻结**，只在中间 12 个解码层（`L24–35`）上训练一个很小的循环适配器：**`35M` 参数，FP32 约 `135 MB`，BF16 约 `71 MB`，占模型参数的 `0.006%`**。训练使用**单张 GPU，总计算费用不到 50 美元**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e14914f7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvmCRDPXDeOYD4icJ7xoTHRVhKM5ZiabQroyeUp4OeIQqdpj3k24GarDBrer9FStl6grJ1icW0Lu9sbyvR6fs6MibcWLPbSoQjoJQQw%2F640%3Ffrom%3Dappmsg)

**一个 35M 参数的循环适配器，给 552B 的 DeepSeek-V4.1 带来了什么：**

* **全精度准确率从 `75.8%` 提高到 `84.8%`：**

  在 33 道中等和困难的 **LiveCodeBench v6** 竞赛编程题上，使用官方单元测试评分，token 上限为 `32,768`。所有循环配置，无论是 `2` 轮还是 `3` 轮、是否启用对比解码，都超过了原版全精度模型。总体最高提高 **9.1 个百分点**；在 13 道最难的 AtCoder 和 LeetCode Hard 题目上，从 **`61.5%` 提高到 `84.6%`，增加 23.1 个百分点**。
* **思考 token 减少 `27%`，抵消了额外一轮的开销：**

  12 层重复运行后，每个 token 的层执行次数从 `40` 增至 `52`，增加 `30%`；但 `<think>` 输出从 **`16,979` 减至 `12,436` 个 token，减少 `26.8%`**。算到每个答案，总层执行次数反而**减少约 5%**，约为 `647k` 对 `679k`，KV cache 内存也减少了 `27%`。
* **让 `1.75-bit` 本地 Mac 追平云端全精度版，准确率从 `57.6%` 回升到 `75.8%`：**

  把 `552B` 模型的路由专家压缩 `9.1` 倍，降到 `1.75 bit`、专家权重约 `111 GB` 后，总体编码准确率下降了 18.2 个百分点，从 `25/33` 降到 `19/33`；需要 `20k+` token 的证明过程则容易一路耗到 `32k` 上限，只解出 `1/4`。接上我在云端训练的适配器，再启用对比解码 `LoopCD` 后，全部 33 道题的准确率回到 **`75.8%`，即 `25/33`，提高 18.2 个百分点**。在一台 MacBook Pro 上，就追平了原版云端全精度模型的 `25/33`，生成速度约为 `24 tok/s`。同时，那 4 道长推导题**全部解出，准确率 `100%`**，token 用量为 `21,486`。

### 试用一下（macOS 26.2 及以上的 64 GB 起 Apple Silicon Mac，48 GB 用户也可以大胆一试）

```
curl -fsSL https://raw.githubusercontent.com/jasontitus/dsv41-loop-eval/main/install_mac.sh | bash
```

* **不用重新下载权重：**

  运行在 `@beamivalice` 的 **`sushi`** 引擎上，对应 PR `#280`。如果 `~/.sushi/models/` 或 `~/.cache/huggingface/` 中已有 `beamster` 的 `STQ-1.75bpw` 或 `STQ-2.7bpw` 模型包，**基础权重的重新下载量为 `0 GB`**。脚本会下载适配器，让 `sushi` 根据实时可用内存规划专家缓存，适配 `48 GB` 至 `512 GB` 内存，然后在 `:11434` 启动服务。全新下载需要 NVMe 上约 `330 GiB` 的可用空间，其中包括约 `120 GiB` 的 `1.75-bit` Transformer 和 `189 GiB` 的 Engram 查找表。后者从 SSD 流式读取，占用 `0 GB` 内存。内置硬盘较小的用户，可以设置 `STQ_PACK_DIR=/Volumes/<ExternalSSD>/dsv41-stq`。
* **`:11434` 启动后，就可以接入：**
* **浏览器聊天界面：**`open http://127.0.0.1:11434`
* **Claude Code：**`ANTHROPIC_BASE_URL=http://127.0.0.1:11434 ANTHROPIC_API_KEY=sushi claude --model DeepSeek-V4.1-Flash-1017-Sushi-STQ-1.75bpw`
* **本地 OpenAI 兼容 Agent，例如 `Cline`、`Roo Code`、`OpenCode` 和 `curl`：**`http://127.0.0.1:11434/v1`

  。使用 **NVIDIA CUDA（vLLM）**或 **DGX Spark** 的用户，一行命令配置方法见下文。

## 1. 全精度编码基准（云端 vLLM，4 张 RTX PRO 6000）

为了避免挑选有利设置，我对检查点 `R5-A@300` 跑完了完整的 `2 × 2` 组合：**2 轮和 3 轮循环，分别启用或关闭 `LoopCD` 对比解码**。循环版通过 `vLLM` 运行原生 `MXFP4` 全精度配置，与未经修改的原版 `DeepSeek-V4.1-Flash-1017` 比较。

每道题都来自 **LiveCodeBench v6**，涵盖 LeetCode 和 AtCoder 的中等及困难竞赛编程题。评分使用官方单元测试集，设置为 `--effort high`、`temperature=1.0`、`top_p=1.0`、`seed=42`，token 上限为 `32,768`：

| LiveCodeBench v6 测试集（32,768 token 上限） | Mac 原版 1.75-bit（1p） |
| --- | --- |
| 全部 33 道中等与困难题目 | 57.6% (19/33) |
| 13 道最难题目 (AtCoder / LeetCode Hard) | 30.8% (4/13) |
| 20 题标准子集 (8 道中等题 + 12 道难题) | 75.0% (15/20) |
| 4 道长推导难题 (20k+-token 证明过程) | 25.0% (1/4) |
| 思考与输出的平均 token 数 (全部 33 题) | ~20,500 tok |
| 已解出题目的平均 token 数 | — |

| LiveCodeBench v6 测试集（32,768 token 上限） | Mac 循环版 1.75-bit（2p+CD） |
| --- | --- |
| 全部 33 道中等与困难题目 | 75.8% (25/33) |
| 13 道最难题目 (AtCoder / LeetCode Hard) | 53.8% (7/13) |
| 20 题标准子集 (8 道中等题 + 12 道难题) | 75.0% (15/20) |
| 4 道长推导难题 (20k+-token 证明过程) | 100.0% (4/4) |
| 思考与输出的平均 token 数 (全部 33 题) | 17,324 tok (-15%) |
| 已解出题目的平均 token 数 | 12,677 tok |

| LiveCodeBench v6 测试集（32,768 token 上限） | 原版全精度（1p） |
| --- | --- |
| 全部 33 道中等与困难题目 | 75.8% (25/33) |
| 13 道最难题目 (AtCoder / LeetCode Hard) | 61.5% (8/13) |
| 20 题标准子集 (8 道中等题 + 12 道难题) | 75.0% (15/20) |
| 4 道长推导难题 (20k+-token 证明过程) | 100.0% (4/4) |
| 思考与输出的平均 token 数 (全部 33 题) | 16,979 tok |
| 已解出题目的平均 token 数 | ~13,200 tok |

| LiveCodeBench v6 测试集（32,768 token 上限） | 循环全精度（2 轮） |
| --- | --- |
| 全部 33 道中等与困难题目 | 84.8% (28/33, +9.1 个百分点) |
| 13 道最难题目 (AtCoder / LeetCode Hard) | 84.6% (11/13, +23.1 个百分点) |
| 20 题标准子集 (8 道中等题 + 12 道难题) | 80.0% (16/20, +5.0 个百分点) |
| 4 道长推导难题 (20k+-token 证明过程) | 100.0% (4/4) |
| 思考与输出的平均 token 数 (全部 33 题) | 12,436 tok (-27%) |
| 已解出题目的平均 token 数 | 10,270 tok |

| LiveCodeBench v6 测试集（32,768 token 上限） | 循环全精度（2p + LoopCD） |
| --- | --- |
| 全部 33 道中等与困难题目 | 81.8% (27/33, +6.1 个百分点) |
| 13 道最难题目 (AtCoder / LeetCode Hard) | 69.2% (9/13, +7.7 个百分点) |
| 20 题标准子集 (8 道中等题 + 12 道难题) | 80.0% (16/20, +5.0 个百分点) |
| 4 道长推导难题 (20k+-token 证明过程) | 100.0% (4/4) |
| 思考与输出的平均 token 数 (全部 33 题) | 11,953 tok (-30%) |
| 已解出题目的平均 token 数 | 8,898 tok (-33%) |

| LiveCodeBench v6 测试集（32,768 token 上限） | 循环全精度（3 轮） |
| --- | --- |
| 全部 33 道中等与困难题目 | 81.8% (27/33, +6.1 个百分点) |
| 13 道最难题目 (AtCoder / LeetCode Hard) | 69.2% (9/13, +7.7 个百分点) |
| 20 题标准子集 (8 道中等题 + 12 道难题) | 80.0% (16/20, +5.0 个百分点) |
| 4 道长推导难题 (20k+-token 证明过程) | 100.0% (4/4) |
| 思考与输出的平均 token 数 (全部 33 题) | 13,997 tok (-18%) |
| 已解出题目的平均 token 数 | 11,186 tok |

| LiveCodeBench v6 测试集（32,768 token 上限） | 循环全精度（3p + LoopCD）（注） |
| --- | --- |
| 全部 33 道中等与困难题目 | 78.1% (25/32, +3.1 个百分点，注） |
| 13 道最难题目 (AtCoder / LeetCode Hard) | 58.3% (7/12, 与原版持平，注） |
| 20 题标准子集 (8 道中等题 + 12 道难题) | 80.0% (16/20, +5.0 个百分点) |
| 4 道长推导难题 (20k+-token 证明过程) | 100.0% (4/4) |
| 思考与输出的平均 token 数 (全部 33 题) | 13,003 tok (-23%) |
| 已解出题目的平均 token 数 | 9,203 tok (-30%) |

**说明：**这 33 道不重复题目由以下部分组成：20 道题的分层抽样子集，包含 8 道中等题和 12 道难题；13 道最难的题目，其中 4 道与前述 20 题子集重叠；另有 4 道长推导难题。原版全精度模型通过 `DeepInfra` 运行，格式为 `MXFP4/BF16`；循环全精度版通过 `vLLM` 在 `4× RTX PRO 6000` 上运行，采用 `MXFP4` MoE 和 `FP8` MLA KV cache，并发数为 `33`。在 `3 轮循环 + LoopCD` 这一组中，题目 `#3701` 因临时 HTTP 断连未能完成，因此只完成 `32/33`。对齐到同样的 32 道题后，原版全精度模型的总体成绩为 `24/32 = 75.0%`，最难子集为 `7/12 = 58.3%`。

**为什么 2 轮循环是全精度版的最佳点，得分 84.8%，在 13 道最难题目上没有由对变错的情况：**面对多步骤算法题，原版全精度模型有时会一路推到 `32,768` token 的上限，有时则过早认定一个有 bug 的递推关系。在 3 道不同的 AtCoder 或 LeetCode Hard 题目中，原本触顶的运行变成了只用 `14k–21k` token 就通过的答案。再次运行第 `24–35` 层，让推导在连续隐藏状态中得到解决，而不必在文本里反复兜圈。

## 2. 更短的思考链为何能抵消额外一轮的开销

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c8217f5e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvkKh50PqzWs25IFEcibmXNzfrKug1qr1Crc2aqc7XDSjtsrNrsJBCPI1gRLAzyMp8DugrZOu90tzSnIFbtTicYQ9vKxEAVsFA24I%2F640%3Ffrom%3Dappmsg)

循环很自然会引出一个问题：每个 token 的计算量。让中间 12 层（`L24–35`）运行两次，每个 token 就要执行 `52` 次层计算，而不是 `40` 次，增加了 `30%`。

在推理模型中，**每道题的总工作量，等于 token 数乘以每个 token 的计算量**：

**每题层执行次数 = 生成的 token 数 × 每 token 的层执行次数**

在全部 33 道编码题上，每 token 的层执行次数增加 `30%`，却让 `<think>` 长度**减少了 `26.8%`，从 `16,979` 降到 `12,436` 个 token**：

**`12,436 × 52 = 646.7k` 次层执行，对比原版的 `16,979 × 40 = 679.2k` 次。每个答案的总计算量反而减少了约 `5%`！**

在单个 `4× RTX PRO 6000` 节点上，以 `concurrency=33` 同时运行全部 33 道竞赛编程题，**两轮循环的整套测试耗时 54.2 分钟，批处理吞吐量为 126.1 tok/s**，准确率提高了 9.1 个百分点，KV cache 占用减少了 `27%`。

## 3. 让 1.75-bit 本地 Mac 推理重回全精度水平

在 Mac 上本地运行 `552B` 模型，需要极端压缩。`beamster` 的 `1.75-bpw` STQ，也就是 Sushi Trellis Quant 模型包，把 `552B` 模型的路由专家压缩到约 `111 GB`，另外还有约 `10 GB` 的主干和 DSpark，以及两张从 SSD 流式读取、占用 `0 GB` 内存的 Engram 表。推理由 `@beamivalice` 的 `sushi` 引擎提供。

相对 BF16，这种 `9.1` 倍的专家压缩在中等任务上表现还不错，20 道题的标准子集得分为 `75.0%`。**但当模型必须维持一段 20,000 token 的数学证明时，问题就出现了。**细小的量化误差在数千步中累积，使 `<think>` 推理链不断自我怀疑，直到耗尽 `32,768` token 的上限：

* 在全部 **33 道 LiveCodeBench 题目**上，原版 `1.75-bit` 比云端全精度版**低 18.2 个百分点**，分别为 `57.6%` 和 `75.8%`。
* 在 **4 道推导链最长的难题**上，全精度版平均使用 `24,334` 个 token，而原版 `1.75-bit` 的成绩从 **`100%（4/4）`跌至 `25%（1/4）`**。其中 3 道题都触及了 `32,768` token 的上限。

在 M5 Max MacBook Pro 上加上循环适配器后，生成速度约 `24 tok/s`，API 费用为 `0` 美元，全部 33 道题上**损失的 18.2 个百分点被完整补回**：

| 配置（32,768 token 上限） | 引擎与硬件 | 全部 33 道编码题 |
| --- | --- | --- |
| 原版 1.75-bit（1 轮） | sushi · Mac (128 GB RAM) | 57.6% (19/33) |
| 循环版 1.75-bit（2 轮，R4-B'@200，STQ 权重训练） | sushi · M5 Max MacBook Pro | 66.7% (22/33, 69.7% 宽松判分) |
| 循环版 1.75-bit（2 轮 + LoopCD，R5-A@250，云端训练） | sushi · M5 Max MacBook Pro | 75.8% (25/33, +18.2 个百分点!) |
| 原版全精度（1 轮参照） | 云端 MXFP4/BF16 集群 | 75.8% (25/33) |

| 配置（32,768 token 上限） | 13 道最难题目 | 4 道长推导难题 |
| --- | --- | --- |
| 原版 1.75-bit（1 轮） | 30.8% (4/13) | 25.0% (1/4 · 3 道触及 32k 上限) |
| 循环版 1.75-bit（2 轮，R4-B'@200，STQ 权重训练） | 46.2% (6/13 宽松判分) | 75.0% (3/4, 4/4 宽松判分) |
| 循环版 1.75-bit（2 轮 + LoopCD，R5-A@250，云端训练） | 53.8% (7/13, +23.0 个百分点) | 100.0% (4/4 · 0 道触及上限！) |
| 原版全精度（1 轮参照） | 61.5% (8/13) | 100.0% (4/4) |

| 配置（32,768 token 上限） | 平均 token 数（全部 33 题） |
| --- | --- |
| 原版 1.75-bit（1 轮） | ~20,500 tok |
| 循环版 1.75-bit（2 轮，R4-B'@200，STQ 权重训练） | 19,380 tok |
| 循环版 1.75-bit（2 轮 + LoopCD，R5-A@250，云端训练） | 17,324 tok |
| 原版全精度（1 轮参照） | 16,979 tok |

看第三行和第四行：**我的 `R5-A` 适配器完全在云端 `MXFP4` 权重上训练，训练时从未接触过 `1.75-bit` 的量化噪声。**只把它接到 `1.75-bit` 权重上、不启用对比解码时，即 `ω=0`，量化偏移仍把 `all33` 的成绩限制在 `63.6%`，也就是 `21/33`，长推导难题为 `2/4`。开启**循环对比解码 `LoopCD`，设置 `ω=0.3`** 后，在收尾阶段第 `36` 层之前，沿 `(pass_2 − pass_1)` 方向推动隐藏状态，抵消了这种偏移。**Mac 上 `1.75-bit` 的准确率提高 18.2 个百分点，从 `19/33` 升至 `25/33`，在全部 33 道题上追平原版云端全精度模型的 `75.8%`；4 道长推导题也全部解出，token 用量为 `21,486`。**因此，`install_mac.sh` 在 `1.75-bit` Mac 上默认启用 `LoopCD`，设置 `ω=0.3`；而 `install_cuda.sh` 在全精度 GPU 上默认使用 `ω=0.0`。

### sushi 作者 @beamivalice 的独立复现

发布工具包后不久，`@beamivalice` 就在 Apple Silicon 上独立比较了 `loop=2` 和 `loop=2 + LoopCD（ω=0.3）`。使用的是 `sushi 1.8.1`，启用 DSpark，流式预算为 `95 GiB`；测试题为 AtCoder `abc392_d`，这是一道来自 `fast4` 金丝雀测试集、基线未通过的概率题：

| 测试组（sushi 1.8.1，STQ-1.75bpw） | Loop / LoopCD | 输出 token 数 |
| --- | --- | --- |
| T2 | loop=2, omega=0.0 | 2,236 |
| T2\_cd | loop=2, omega=0.3 | 1,373 (-38.6%) |

| 测试组（sushi 1.8.1，STQ-1.75bpw） | 推理字符数 | 实际耗时 |
| --- | --- | --- |
| T2 | 6,354 | 103.4 s |
| T2\_cd | 3,604 (-43.3%) | 66.0 s (-36.2%) |

| 测试组（sushi 1.8.1，STQ-1.75bpw） | 解码（DSpark） | 单元测试（1e-8 容差） |
| --- | --- | --- |
| T2 | 22.5 tok/s (1.18/rnd) | 42 / 42 通过 |
| T2\_cd | 22.1 tok/s (1.26/rnd) | 42 / 42 通过 |

启用 `LoopCD-Hidden（ω=0.3）` 后，推理文本长度减少了 **43.3%**，**实际答题时间从 `103.4 s` 降到 `66.0 s`，缩短 36.2%**，数学测试仍然 `42/42` 全部通过。`@beamivalice` 还帮我发现了一个问题：我在 `bench_data/lcb_eval.py` 里的评分器，最初是按字符串精确比较 `stdin` 输出，因此会把以 15 位小数打印的 `1/13`，即 `0.076923076923077`，与 `0.076923076923` 判为不同，尽管二者的差值只有 `7.7e-14`。我在提交 `1d16922` 中改用了 LiveCodeBench 对浮点 token 的 `1e-6` 容差。这也让已保存的 `fast4` 运行中的 `abc392_d` 变为通过，同时没有改变 `all33` 中那 33 道整数或字符串题的任何结果。

## 4. 循环怎样接入以及如何用不到 50 美元在单卡上训练

`DeepSeek-V4.1-Flash-1017` 采用因果编码器—解码器布局。第 `0–20` 层充当编码器，生成共享 KV 状态；第 `21–39` 层作为消费层，从这个边界读取状态，同时使用局部的 `128` token 滑动窗口 KV cache，整个过程沿着一条 **4 流 HyperConnection 通道**运行：

```
Token Embeddings + Engram  
  └─> Frozen Encoder + Prelude (L0–L23) ──> Anchor a (4-Stream HyperConnection)  
                                                │  
                   ┌────────────────────────────┘  
                   ▼  
        Zero-Init Gated Workspace Entry  <──────┐  
                   │                            │ Extra Pass (p < T)  
                   ▼                            │  
        Recurrent Core (L24–L35 + Core LoRA) ───┘  
                   │  
                   ▼ Final Pass (optional LoopCD contrastive step)  
        Coda Readout (L36–L39 + Coda LoRA) ──> Frozen LM Head
```

* **与单轮推理逐位一致：**

  第 `0` 轮不使用适配器，工作区门控初始化为零，因此只运行 `1` 轮时，与原版 `DeepSeek-V4.1` 逐位完全相同。`sushi` 和 `vLLM` 会为每轮单独分配 `128` token 的 SWA KV 槽位，避免循环覆盖原有上下文。
* **单张 GPU 训练 552B 模型，费用不到 50 美元：**

  训练代码最初是受 **`UnstableLlama/exl3-qlora`** 启发的 MLX 移植版，后者建立在 **Turboderp 的 `ExLlamaV3`** Trellis 量化和 Hadamard QLoRA 数学方法之上。我们预先计算冻结的第 20 层状态，每 token 为 `40 KB`；再通过 MLX 融合后的 `4-bit mx.gather_qmm` 内核，把官方 `MXFP4` 路由专家从主机 DDR5 内存流式送入，MoE 层因此提速 `95` 倍。这让全部 `300` 步 SFT 都能在单张 GPU 上完成：第 `0–100` 步使用 `96 GB` RTX PRO 6000，第 `100–300` 步使用 `141 GB` H200，并将全部 12 个核心层固定驻留。总计算费用约 **44 美元**。

## 推理引擎与运行方法

所有内容都已开源：适配器，包括 `R5-A@300` 和 `R4-B'@200`；Mac 和 CUDA 一行命令安装脚本；无需 fork 引擎的 `vLLM` 插件；`sushi` Metal 集成，以及单元测试评测工具包：

**Apple Silicon 64 GB–128 GB (也可大胆尝试 48 GB, macOS 26.2+)**

* 推理引擎：beamivalice/sushi (PR #280) 通过 NVMe 流式加载专家
* 基础权重：beamster/DeepSeek-V4.1-Flash-1017-Sushi-STQ-1.75bpw (~330 GiB NVMe 占用，含 Engram)
* 运行方式：

```
curl -fsSL https://raw.githubusercontent.com/jasontitus/dsv41-loop-eval/main/install_mac.sh | bash
```

**Apple Silicon 256 GB–512 GB (M3 Ultra, macOS 26.2+)**

* 推理引擎：beamivalice/sushi (100% 固定驻留内存)
* 基础权重：STQ-1.75bpw 或更高精度的 STQ-2.7bpw (~450 GiB NVMe 占用)
* 运行方式：

```
QUANT=2.7bpw curl -fsSL https://raw.githubusercontent.com/jasontitus/dsv41-loop-eval/main/install_mac.sh | bash
```

**NVIDIA CUDA (4× >=94 GB or 8× 80 GB GPU)**

* 推理引擎：vLLM (>= 0.34.1rc1 nightly 版) + dsv41\_loop 插件 (MXFP4 + FP8 MLA)
* 基础权重：deepseek-ai/DeepSeek-V4.1-Flash-1017
* 运行方式：

```
curl -fsSL https://raw.githubusercontent.com/jasontitus/dsv41-loop-eval/main/install_cuda.sh | bash
```

也可以参阅 `vllm_loop/README.md`。

**联合运行 4× / 8× NVIDIA DGX Sparks (200 GbE)**

* 推理引擎：vLLM Ray TP=4/8 + NVMe Engram offload
* 基础权重：deepseek-ai/DeepSeek-V4.1-Flash-1017
* 运行方式：在 `jasontitus/dsv41-loop-eval` 中执行。

```
./run_sparks_vllm_cluster.sh 2-3
```

### 代码、权重与致谢

* **Mac 和 CUDA 一行命令安装脚本、权重及评测工具包：**`jasontitus/dsv41-loop-eval`

  。各个 LiveCodeBench 子集的题目 ID 列表在 `bench_data/` 下。
* **循环训练器与 `vLLM` 插件 `vllm_loop`：**`jasontitus/mlx-stq-trainer`

  。
* **Apple Silicon 上 sushi 循环解码器的 PR：**`beamivalice/sushi#280`

  。
* **致谢：**

  非常感谢 **`UnstableLlama/exl3-qlora`** 和 **Turboderp 的 `ExLlamaV3`**，它们启发了流式 MoE QLoRA 训练器的基础实现；感谢 **`@beamivalice`** 开发 `sushi`，并提醒我关注 Apple 的 **LoopCD** 论文，编号为 `arXiv:2610.02185`；也感谢 **`beamster`** 提供 `STQ-1.75bpw` 和 `STQ-2.7bpw` 的 DeepSeek-V4.1 模型包。

接下来，我会在 Apple Silicon 上测试 `STQ-2.7bpw`，把全精度评测扩展到 `104` 道 LiveCodeBench 题目、`GPQA Diamond`、`AIME 2025/2026` 和 `SWE-bench Verified-mini`，并探索 RLVR，让模型学会什么时候该多进行一轮循环。

## 参考链接

* 原文：<https://blog.tiltastech.com/projects/looped-deepseek-v41-recurrent-depth/>
* 安装脚本与评测工具包：<https://github.com/jasontitus/dsv41-loop-eval>
* 循环训练器与 vLLM 插件：<https://github.com/jasontitus/mlx-stq-trainer>
* sushi 循环解码支持：<https://github.com/beamivalice/sushi/pull/280>
* LoopCD 论文：<https://arxiv.org/abs/2610.02185>

[阅读原文](https://blog.tiltastech.com/projects/looped-deepseek-v41-recurrent-depth/)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3d91c2cf&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650458279%26idx%3D1%26sn%3Dbb9808d044492ba226774bea4f3103a6)
