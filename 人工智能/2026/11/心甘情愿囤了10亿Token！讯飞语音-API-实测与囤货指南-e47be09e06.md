---
title: "心甘情愿囤了10亿Token！讯飞语音 API 实测与囤货指南"
source: "AI异类弗兰克"
category: "人工智能"
score: 70
published: "2026-11-25T17:28:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2Njg0OTEyNQ==&mid=2247498489&idx=1&sn=aad342427c9afc091e2d8d7e33b1662a"
tags: ["SparkAudio 1.0", "语音听写V2.0", "讯飞API"]
---

# 心甘情愿囤了10亿Token！讯飞语音 API 实测与囤货指南

KOL实测科大讯飞上线全国产算力语音基座SparkAudio 1.0与语音听写大模型V2.0，并附年终促销囤Token指南。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2Njg0OTEyNQ==&mid=2247498489&idx=1&sn=aad342427c9afc091e2d8d7e33b1662a)

## 内容

原创 FrankGPT 2026-11-25 17:28 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b017a360&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F4KW1YfFgWQlkicR5HbMViceWexQmfRkE0RvL65tiahlxWh0IRhdiapGc3yqU8HZYMY6NSNw9XIBggGZg4DibOWlcan3iaMelb9AXicamg1hL5pY4pU%2F0%3Fwx_fmt%3Djpeg)

AI语音这一块，企业还得看讯飞

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=6db73a34&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQliaFTsXf2QXNj2qQrHMhRuM62s91TiaCjIHJemNqNSJ9XcHLJ1FwyuKC2b7MzF5xHEE6WHp1um78iaF6ISViacv1g7uefiaylecR9k%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D0)

去年十月，大家聊起讯飞语音，讨论最多的还是声音复刻和超拟人合成。

上传几秒钟的一句话录音，就能复刻出多语种和多方言，就连咳嗽、笑声这些细节都能带出来。

那时候行业里卷的，是让 AI 开口说话越来越像真人。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=387d7700&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQmnOWpzB0VhiaMiaQeXWlU9rojQSe9RCG6vUc8icJxiagzkmI2A5ZpHDTk92XXMrs4KwQFuWK2Xic3RgJvibs0waKFsApFT1aTBLboMA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

转眼过了一年。等真把语音能力放进企业业务里跑，很多技术负责人和开发者才发现，真正卡脖子的环节变了。

AI 说得像人，很多时候是锦上添花。AI 听不懂人话，业务直接卡死。

不管是智能客服每天大量的通话记录，还是企业要批量处理的会议纪要和视频字幕，只要进了真实业务环境，Labs里那套标数立马失效。

客户但凡带点方言，或者电话那头背景嘈杂，转出来的文字就错漏百出。

最后公司还是得安排专人去处理，省下来的开发预算全贴进了人工返工里。

正好最近讯飞开放平台刚上线了全国产算力训练的语音基座大模型 SparkAudio 1.0，以及面向开发者的语音听写大模型 V2.0。

正好赶上平台的年终大促。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0c44b3a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F4KW1YfFgWQnmcv8ibZvzVO9ic3icgtLiaxPJlE93OM8Hj9ibyHDaIDd0NuictCmoEk0uicNgBNZfTwibKRdEFDlnIayZWaLl0Oicpg3wQTBY2mO48iahc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**年终钜惠专场直达入口**：

**<https://t.xfyun.cn/1Xw1UL>**

这一年下来，讯飞在听清和听懂这件事上到底补齐了多少？

拉到真实的企业批量场景里跟其他方案比，它强在哪，短板又在哪？

## 01

## 一年过去，讯飞这次把语音拆成了两步棋

很多团队在选型语音 API 时容易犯迷糊，分不清基座模型和具体接口的区别。

看懂讯飞今年这套更新，其实只要抓住两个核心产品就行。

**第一步棋，是放在底层的语音基座大模型 SparkAudio 1.0**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5953fcb2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F4KW1YfFgWQmic9JQrJSGdqSoK9egjJm0iaMVBCicGd6nQF5lbIZozNdkvP0AetRzZzrxgB8kfTsyxkyVUpvSpKcbL3uv5a0cJpazicW9eib26icj4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**SparkAudio 1.0 产品入口：**

**<https://www.xfyun.cn/services/Spark_Audio_1.0>**

它干的活，是让机器从听清声音，往前走一步变成听懂场景。

它支持文本和语音双模态输入、文本输出，官方口径覆盖 99 种语言和 202 种方言。

除了基础的语音转写和多语言翻译，它还能识别环境音、做说话人分离、捕捉情绪线索，甚至直接围绕一段音频做问答。

对看重数据安全和自主可控的企业来说，很关键的一点在于，它是基于昇腾 910B、海光 BW1000 等全国产算力完成全流程训练的。

按官方发布的数据，相比上一代 Preview 版本，SparkAudio 1.0 整体效果提升 20%，响应时间降低 15%，成本直接降了 60%。

**第二步棋，是直接面向开发者落地的应用层产品：语音听写大模型（中英）V2.0**

如果团队当下就要上线客服短句记录，语音搜索或者实时人机交互功能，直接对接的就是这一项接口。

它基于专项优化的 Spark-ASR-2.0 模型构建，专门针对 60 秒以内的短音频做实时转写优化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=90797630&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F4KW1YfFgWQkrtcBuws6IX7tYdpO5wibAANJ0CCasu9SVM7mgkiaafsBvdOsTuicP7o7kIhXCSKKnETRxu6xWbf9gjF84Kea26cvBZU0YibU75Dw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

官方参数支持中文，英文以及 202 种方言自动识别切换，不需要手动指定语言类型。

对业务侧最友好的设计是文本规整能力。

接口可以自动补充标点符号，规范整理口语中的数字，单位，公式和英文表达，同时过滤无意义的口头语气词。

它还支持配置企业专属的应用级热词，会话热词和上下文信息，最大程度降低产品型号，行业术语的识别偏差。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=75978758&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQkmWicDfW5DdaBhmiaR12c0mk4yQNp4ann4R6VWUTFDiciciazicJbkEgiaYQNm83C7mUuCCfVZ7KxtN53sSPlibSpyo5KLMiaqAycCz7eo%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**语音听写大模型（中英）V2.0 产品入口：**

**<https://www.xfyun.cn/services/spark_asr_zh_en_v2.0>**

**如果业务场景更偏向长录音批量转写，或者需要多情感拟人语音播报，讯飞开放平台同产品线内，还有——**

**「录音文件转写大模型版」**

**`https://www.xfyun.cn/services/asr_llm`**

**「超拟人语音合成」**

**`https://www.xfyun.cn/services/smart-tts`**

**可以直接搭配使用。**

## 02

## 别看实验室跑分，拉到企业真实场景里比一比

现在市面上的语音识别公开榜单，其实已经卷到地板上了。

在安静环境下念标准普通话，各家垂类 API 和通用多模态大模型早拉不开差距了。

真正决定企业要不要买单的，是音频进了客服工位、吵闹街头或者带口音的会议室之后，到底还要人工改多少字。

先看讯飞官方白皮书公布的九场景实测数据（采用 WER/CER 错误率指标，数值越低越好）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a4bfae11&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQmudrwwF1IZyibq5pOWLo4486iatcDteyMZLlcglLxgibsU4JrQGIyltO7jNYsGvYKlINgch3zKoPQeBXt3CtBDL9U3B6rgX7jmko%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**方言是差距最大的一张牌**，讯飞给到的官方数值是 8.05%，同期对比的业界 SOTA 是 26.62%，直接差出 18.57 个百分点。

**复杂声学环境扛得住**，高噪场景 20.21% 对比业界 SOTA 的 36.78%，小音量场景 10.32% 对比 15.44%，在真实嘈杂环境下的稳定性优势很明显。

**文本流畅规范性很省心**，误差 5.46% 对比业界 SOTA 的 9.78%，直接决定转出来的文字能不能拿去用，少花多少校对人力。

光看数据还不够，我这边也拿真实业务里最容易翻车的语料，跟同类方案做了一组小实测。

**先上高噪环境，直接找竞品同台对比。**

我专门选了一个非常嘈杂的食堂环境，在现场外放美食博主做菜的视频原声，模拟企业批量处理嘈杂视频字幕、或者一线嘈杂通话的场景。

先用阿里的通义听悟跑了一遍，紧接着换讯飞的 Spark-ASR-2.0 跑同一段声音。

嘈杂食堂 · 通义听悟

嘈杂食堂 · Spark-ASR-2.0 

对比下来，Spark-ASR-2.0 的表现确实稳。

在这种人声和环境音混在一起的噪场里，所有字识别得都非常准确。

更省心的是它的文本流畅规范度，标点和语句顺手就帮你理顺了，拿出来基本不用做大面积的二次校对。

为了再测测日常办公里的真实交流感，我又换了一个噪音稍弱的环境，点开一段口速较快的视频，专门测吞音和漏字。

弱噪环境 · 快速输出观点 

这种随性聊天最考验模型对自然口语和中英数字混说的适应力。

跑下来的结果很干脆，包括专业名词在内，每一个字都识别得很准确。

企业如果落地在强专业领域，别偷懒直接裸跑，把接口自带的应用级热词和上下文功能配上是必选项。

接下来，上企业客服最怕的方言大考。

做全国业务的企业都懂，普通话线路报表再好看，一遇到广东、西南或者西北客户来电，识别率立马掉一档。

我先丢了一段粤语进去试水。

粤语方言

结果很干脆，整段粤语方言直接准确转成了规范的普通话文字，没有出现乱码或者强行音译的尴尬。

接着我又找了一段更好玩的经典名场面，大家肯定都看过。

电影《举起手来》里，被称为斯坦森郭达的那段陕西话，地道的大唐雅语。

我就想看看它能不能把里面的每一个字都精准揪出来。

果然不出所料，不光是主干台词，连人物说话时的感叹词、语气后缀，还有那些地道的地方话表达，全都被精确识别了出来。

这也印证了在方言场景上，讯飞的官方错误率是 8.05%，而业界 SOTA 是 26.62%，直接拉开了 18.57 个百分点。

这里顺便给准备接入的开发团队提个醒：**语音听写大模型 V2.0 的单次音频上限是 60 秒。**

做客服短句、实时语音输入和短指令交互非常顺手。

如果你们要处理一小时以上的长会议，应用侧需要自己做分段切片再汇总，接口本身不会直接帮你生成会议纪要。需要情绪识别、说话人分离或者复杂音频问答的场景，则直接往基座 SparkAudio 1.0 上靠。

这套接入逻辑其实不复杂，开放平台控制台实名认证后就能领免费额度先跑通 Demo。

如果你们测完觉得对胃口，正好看看年底这波大促怎么买最划算。

## 03

## 技术过关了，年底这笔企业采购账怎么算最划算？

技术负责人看准确率和接入成本，老板和采购看合规与预算。

讯飞开放平台本身具备国家信息安全等级保护三级资质和 SLA 保障承诺，加上这次底层跑在国产算力上，过企业内部招采审核的阻力会小很多。

正好赶上讯飞开放平台的年终钜惠专场，如果是明年有明确语音调用需求、或者年底手里还有预算余量的团队，趁现在把额度囤下来，确实能省出一笔不小的开支。

![语音模型越来越多，开发者到底该怎么选？ - 声网](https://wechat2rss.bestblogs.dev/img-proxy/?k=20065337&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQkY7dpPSZZ5WTb8Bsn7cAiclhIdS6IBrIIiaTHndt0qYKka31g3gdxtkrvlicvgHzoqHpSm8EaONjTEXzCefPmfx6lUdMcVuorE5A%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg)

下面我把官方活动的核心规则拆解成四项可直接参考的采购思路。

**第一项是全场限时七折优惠。**

新老用户同享，无起购门槛，上不封顶。

注意页面标明了部分商品不参与，下单前以活动页实际显示为准。

**第二项是新客专享六折券。**

最高立减 1000 元，每人限用一次。

使用有两个明确限制，一是**不与 7 折、礼品卡叠加**，

二是**券有效期截止到 2026 年 12 月 31 日**，过期自动失效，比较适合首次尝试的新团队在年底前完成首购。

**第三项是礼品卡储备。**

充 700 元得 1000 元礼品卡，**使用期限不限**。

购买金额也没有上限，可以同时购买多张，之后可能很难再有这么高性价比的选项了，算是买的越多越划算。

而且礼品卡胜在不限期，很适合年底消化预算、明年慢慢消耗的囤一次用一年需求。

**第四项是满额七档 AI 能力礼包。**

活动期间累计实付满 2000 元起，共分七档。

最高 20 万档可解锁标称价值 180280 元（约 18 万元）的组合权益，里面包含 Spark-X2.6 Tokens、Spark-Audio-1.0 Tokens、礼品卡、AStudio 积分和 1V1 技术支持等。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=eecee589&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQkbEAQ0oT25npWiaCD5YKIzeycdq3CicaovcTFlPiboPsnnkicVpD1WvDjExBcRYfAk3YXBAZvUS9MyQqBMuI6ZztxZ6jMsS9N0DmY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

大促活动入口：<https://t.xfyun.cn/1Xw1UL>

最后给准备接入的团队整理了最省事的两步落地路径。

**第一步，先免费验证**：

直接去讯飞开放平台完成注册和实名认证（走公司账记得直接做企业认证），建一个应用领免费额度，把你们自己的真实业务录音丢进去跑一遍。

**第二步，趁窗口锁优惠**：

趁活动锁定优惠。测试符合预期后，在 **2026 年 12 月 31 日新客 6 折券到期前**，根据团队明年的调用体量，选新客券、7 折直购或者礼品卡囤货，大额采购直接走实付冲满额礼包档位。

**年终钜惠专场直达入口**：

**<https://t.xfyun.cn/1Xw1UL>**

（点击文末 **阅读原文** 也可以直达活动页，链接我顺手置顶在评论区了，建议先领免费额度测完再决定买哪档。）

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=75fcc934&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F4KW1YfFgWQkdDE8hWcMU21SfShJxpwicjIpJyJcsaE9DVFMLGbKq9X93HoMjTrxzzibVjQe3rDNfkaGU1Imft1jf6Sr9NWKQfdDaUek36Mbn8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=6db73a34&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4KW1YfFgWQliaFTsXf2QXNj2qQrHMhRuM62s91TiaCjIHJemNqNSJ9XcHLJ1FwyuKC2b7MzF5xHEE6WHp1um78iaF6ISViacv1g7uefiaylecR9k%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D0)

**朋友圈会发一些具体的案例和商业化日常～**

**AI交流，欢迎加我本人微信：FrankGPTs**

[阅读原文](https://t.xfyun.cn/1Xw1UL)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=43ede0b9&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2Njg0OTEyNQ%3D%3D%26mid%3D2247498489%26idx%3D1%26sn%3Daad342427c9afc091e2d8d7e33b1662a)
