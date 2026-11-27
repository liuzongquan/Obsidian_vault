---
title: "推理吞吐提升60%！中科类脑要做国芯国模的价值放大器"
source: "智东西"
category: "综合"
score: 75
published: "2026-11-27T16:55:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652815292&idx=1&sn=e2d39b4e9019d90de6cdefabc6a8d636"
tags: ["中科类脑", "昇腾超节点", "KV Cache"]
---

# 推理吞吐提升60%！中科类脑要做国芯国模的价值放大器

中科类脑围绕昇腾超节点与智谱 GLM、DeepSeek 做软硬协同优化，称推理吞吐提升60%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652815292&idx=1&sn=e2d39b4e9019d90de6cdefabc6a8d636)

## 内容

原创 三北 2026-11-27 16:55 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e760721f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F8Eyv4o4AcuoQMVribngVuKXe76Iicp7vNtztrDSysjAn6Nhd9oVKJ0HLvRicUfxicTPnB5urtf4gTlH4LxTfOluHiaxJo0hXuCNiaZBYMa9DtbexQ%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=822839e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcurVZu2hlnAsAmWADmASX7p0Nq6cmS6fia9LUia2bOR8UUZAwA8WAFEzcbJxsDybNgRhMBJWUzwawmNcvprHRgsiaibELgOYaBGfNDQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**李飞飞说AI就是计算，马斯克忧心算力成本，国芯国模如何破局？**

**作者 |**三北

**编辑 |**漠影

**AI行业，正进入一场更复杂的算力竞赛。**

11月22日，“AI教母”、斯坦福大学教授**李飞飞**在AMD入职一周感想中说：“**AI就是计算，计算就是AI。**”同日，**马斯克**谈算力投入时则感慨：“要启动、冷却并稳定运行如此**庞大的计算能力**极其困难，明年的**资金短缺**问题也将非常严重。”

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bfc5e743&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4Acuqy9A67gboedxhziaWCpGWaJYf2icFarR3IqKj1KbBu4hiaYQEHYC6kns2jFHE3PqVI090RrXzxrqyQ2U67zE4VVoD4mhtYxSWuak%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac3be793&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4Acup95ibPGMiccDPo3kF2AfMk8jy8GS9cktjzr73lKicPSvD5NlajMuyibQluK1WWI0d12vJ8dSUvK3foeyicdGw6MaKk40YNKm6ZkFb0%2F640%3Ffrom%3Dappmsg)

▲马斯克与李飞飞同日在社交平台X上谈及AI算力问题

两句话放在一起，道出了当下AI产业的一个现实处境：**模型能力需要计算支撑，但计算规模并不直接等于有效产出。**

对国产算力而言，芯片供给逐步丰富之后，如何**让更多算力真正转化为稳定、高效、可持续交付的Token**，正在成为基础设施升级的新课题。

明星国产“Token工厂”**中科类脑**的实践，为产业提供了一个观察样本。

这家2017年成立的AI Infra企业，正围绕**大模型推理优化、异构算力调度与能源优化**构建全栈技术体系，并聚焦**华为昇腾超节点、智谱国产模型**等开展优化，试图把国产算力的硬件优势转化为更高的Token吞吐能力。

从一家AI Infra运营服务商的实践出发，我们或许能进一步理清：当算力规模持续扩大，**推理效率**如何成为国产超节点释放性能潜力的关键一环。

***01******.***

**推理支出首超训练**

**超节点开算Token账**

知名行研机构Gartner预测，2026年全球AI优化型IaaS中，推理支出将达233亿美元，首次超过训练的190亿美元；推理支出占比将达到55%，预计2027年进一步升至59%。这意味着，AI基础设施的竞争正在从单纯比拼算力规模，转向同时比拼推理效率与单位算力产出。

超节点通过高带宽、低时延互联和统一内存编址，将多张加速卡整合为更大的计算资源池，但硬件资源池化并不意味着推理效率自动提升。随着模型参数规模、上下文长度和请求并发数增长，KV Cache占用的存储资源持续增加，计算、存储与通信之间的协同调度，成为影响Token吞吐的重要因素。

中科类脑围绕智谱GLM、DeepSeek等大模型在昇腾超节点上的部署，开展的正是针对上述环节的软硬协同优化。其中，超节点原生KV Cache共享池、配置联合建模搜索和负载动态感知调度，构成了其推理优化的重要技术路径。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b070160f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4Acuox8rp1TbtAJbnVnY7kNibT4EQicleCc3Nyhia3eSQfg08EVGWZBuzAicUhgqqAubjRpQFnXUnqIAAVJpLRfG0kwBZMTibLJOJ1BIMo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

以GLM-5.1在昇腾910C上的测试为例，在W4A8、64K上下文、TP16配置下，中科类脑通过KV Cache共享池以及稀疏注意力KV Cache管理的优化，将推理并发数从2提升至8，达到4倍；峰值解码吞吐从39.41 tokens/s提升至63.01 tokens/s，达到原来的1.6倍。

这些数字背后，超节点的竞争开始算一笔更细的账。

卡的数量、互联带宽和内存资源构成了算力基础，而软件与系统工程能力则决定这些资源能否充分释放。中科类脑正在尝试将自身业务从算力建设与调度，进一步延伸至超节点推理效率优化和Token运营服务。

***02******.***

**聚焦推理优化**

**把超节点变成“Token泵”**

算力上限由超节点硬件规模决定，而Token产出效率，本质是模型、内存、计算资源协同调度的结果。

中科类脑围绕推理链路中的关键瓶颈，从底层优化到集群调度逐层提升效率，让超节点更像一台持续运转的“Token泵”。

**1、KV Cache进共享池，长上下文推理不再卡显存**

大模型生成回答时，通常需要保存此前计算得到的Key和Value信息，也就是KV Cache。随着上下文变长、并发请求增加，KV Cache占用的显存不断上升，逐渐成为长上下文推理的容量瓶颈。

对于采用稀疏注意力的模型，每一步计算可能只访问部分历史KV，但完整历史仍需要保留。Decode阶段还要随每个Token动态选择历史KV，传统多级缓存路径容易带来额外的数据中转和管理开销。

中科类脑提出超节点原生共享池（SuperPOD Native KV Cache Pool），将超节点统一管理域内分散的内存组织为共享池，让数据存放与计算实例选择解耦。完整MLA KV可以存入共享池，NPU侧仅保留热点数据和当前计算需要的KV。

在具体实现中，中科类脑通过Slot Map、统一索引搬运、固定缓冲区和有效条目标记等机制适配NPU图模式，并让数据搬移与Attention计算相互重叠。这样既保留原有Top-K选择和KV计算语义，也减少了逐Token稀疏访问中的搬运开销。

正如前文提到的测试数据，其在GLM-5.1的昇腾910C配置下，将推理并发数提升4倍，峰值解码吞吐提升约60%。共享KV存储还支持Prefill阶段的前缀复用，以及Decode阶段的逐Token稀疏访问，有助于减少HBM占用并提升长上下文并发。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d71cd7a7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcurcDwEv1BffPYYHOQPFByhhzANcyexEdW2XrokmhvIrOjNvcm2m7Jz9qhibT8JTuqwLo74tw47KAdJAlibmXGzQn52OFGwYgAPBs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**2、部署配置先建模，超节点切分有据可搜**

超节点能够将数百张卡整合为一个灵活资源池，资源可以切分，但切分方式是否最优？仍打一个问号。

TP、EP、DP等并行策略，以及Prefill和Decode的部署形态，组合空间非常庞大。MoE专家负载、MLA或DSA的访存特征、不同输入输出长度带来的阶段差异，还会相互影响。若依靠经验调参或实机暴力试错，成本将随资源规模快速增加。

中科类脑基于AISimulate开展定制化建模，将MoE专家负载、MLA/DSA访存特征和Prefill、Decode阶段差异纳入计算模型，并通过算子Profiling与内存建模进行校准。

目前，团队完成了SGLang与AISimulator对接，通过算子Profiling和内存建模，将超节点吞吐预测相对误差控制在10%以内。系统可以结合业务长度分布、并发量以及TTFT、TPOT等服务指标，联合搜索TP、EP、DP并行策略和Prefill、Decode部署形态。

这套方法的价值在于，将部署配置从经验调参转向可预测、可迭代的联合建模。模型版本或业务负载发生变化时，系统可以重新搜索配置，降低重复试错成本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8101db40&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqrOm2zicghIa5UhibIicf0XPkhqGkicCbpuUvcOApTxooLBVBtUqVeEAFPVOkzuVxxGsFIJ2vlxEtxr09GibicuyHtXOryEI12wRgRU%2F640%3Ffrom%3Dappmsg)

**3、让算力随推理负载动态调整，长短请求都跑得更满**

大模型推理通常分为Prefill和Decode两个阶段。Prefill负责处理输入上下文，Decode负责逐步生成输出，两者对计算资源和显存容量的需求存在差异。

当用户输入和输出长度不断变化时，固定的Prefill与Decode资源配比，很难始终满足吞吐和时延要求。中科类脑提出ATP（负载自适应调度）动态调度策略，按请求选择固定TP实例，运行过程中保持TP度不变，同时允许实例迁移，并根据负载压力和SLO风险动态调整Prefill与Decode角色。

系统还将KV容量纳入调度约束，根据实测单步时间、请求长度和时延风险选择实例。面对长Prefill即将产生的KV占用，调度策略能够提前预判Decode侧压力，并调整资源分工。

在中科类脑的测试中，ATP实现在满足SLO的前提下，服务容量最高达到LoongServe的2.6倍。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c4b9d61&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4Acuqs0xBUg4pPaEtYNZs4JJuV7VsUZ6uK1VQuME0ANKd5ANLMicyBaBYubBQ2kY3H3p3ibnQoWsv2Adl1X9BG1O7FX0X5QXpKqKYoQ%2F640%3Ffrom%3Dappmsg)

此外，团队还针对SGLang MegaMoE路径接入CANN MegaMoE Kernel，通过融合执行促进MoE通信与计算重叠，实测TTFT和TPOT分别降低26.2%和9.1%；围绕MLA Attention Kernel的优化，也使Decode吞吐提升约10%。

从KV Cache管理、配置搜索到动态调度，这些技术分别作用于存储、计算和通信环节，最终目标都是让超节点中的更多资源持续参与有效推理。

***03******.***

**全链路优化**

**做国芯国模生态的价值放大器**

单点推理优化能够释放硬件性能，但要在高算力成本下实现商业化，仍需打通从能源、算力到模型和应用的全链路。中科类脑围绕L1能源至L5应用搭建商业生态框架，业务覆盖推理优化、异构调度与运营平台，试图通过系统级协同提升国产算力的使用效率。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7ceb43ae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcupmUpg4Foc15gElZzVicNQL2D2gIq3SvZ3BM9ygIkhvVRvq9uBn3cVlDZLqdGaVFX7dlVbmvicwt6lictLcPKm85VaiaY1HdxcicfbY%2F640%3Ffrom%3Dappmsg)

▲中科类脑商业生态全景

在底层资源层面，中科类脑将能源优化与异构算力调度纳入同一体系。L1能源层涉及园区、枢纽等场景的算电协同，着眼于降低底层能耗；L3基础设施层则已适配6款主流国产芯片，累计调度算力超过3.8万P，通过异构调度将不同架构、分散部署的算力整合为统一资源池。

在资源整合之外，公司也在通过运营平台承接算力需求。目前，BitaHub异构算力云平台聚合算力超过5000P，综合使用率超过90%；BitaFlow企业级大模型API网关日均Token调用量达1.5亿。两大平台面向大模型开发、AIGC、数字人及科研创新等场景提供服务，推动算力资源与实际业务需求对接。

连接能源、算力与模型的关键，是中科类脑自研的灵梭OS。该系统定位为面向AI基础设施的算电模一体化操作系统，向下统筹电力与异构算力，向上连接大模型生态，尝试实现全栈资源的协同管控。其核心目标是将算力投入与运行效率纳入统一管理，让算力资源的使用和投入产出比更具可衡量性。

生态合作方面，中科类脑近期也参与了多项国产AI全栈协同项目。在刚刚结束的IDEA大会上，公司参与启动由粤港澳大湾区数字经济研究院（IDEA）发起的“AI全栈模型生态合作计划”，与阿里云、腾讯云等企业共同推动全栈协同创新；11月初，公司还作为发起单位之一加入华为安徽算力MaaS生态联盟。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ec85ff0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqEaGX43YJnL7t6XRibbw63GmYeibEeRekADGHfFWDgoQzua4YccHziapKdxWxT7SSNtme7GNK7ddJU2ibyyH6PiaTl6oDTlN3Uw6pw%2F640%3Ffrom%3Dappmsg)

▲AI全栈模型生态合作计划启动仪式现场

与此同时，中科类脑已在昇腾超节点上对GLM、DeepSeek等国产模型进行深度适配。结合芯片适配、异构调度、运营平台及生态合作，其业务正从单点推理优化延伸至国产算力与模型的协同应用，探索将局部性能提升转化为更大范围的国产AI基础设施效率。

***04******.***

**结语：算力基建下半场**

**效率决定价值**

AI产业算力投入持续加码，芯片、服务器、机房、电力都意味着高昂资本开支；叠加模型推理需求暴涨，Token正成为衡量AI服务产出与成本的核心标尺。在此背景下，基建竞争重心正从比拼资源规模，转向比拼系统效率。

超节点搭建更大的计算与内存资源池，推理优化削减存储、计算、通信开销，异构调度动态适配业务负载，能源优化压低单 Token 综合成本，多重环节共同决定算力利用水平。中科类脑的技术路径，代表国产算力基建的重要发展方向之一：依托超节点推理优化挖掘硬件潜能，再封装成异构算力调度与 Token 运营服务，从而放大国芯国模生态价值。

当算力越来越昂贵，单纯增加芯片数量的边际收益将受到更多约束。能够让同样的芯片、同样的电力产出更多有效Token，才有机会在下一阶段的AI基础设施竞争中建立真正的效率优势。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=30f34285&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4Acuo6QgWG1khhLzE6v3PcF48D8flNzoAeUCdqI0mCAhIT26HPvPDUqbiakqAM69eqdybFLS7vIAr93sqlVgYwl5ssZicgBWvNnPlDA%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef118cc8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4Acuowbeib4xrcbZiacWyJSy0LtV6sgTzg3PialswLIIiaTICMsQW8jV71DZMVt9EKyibVLpprAktZTrVlhfY7vY1uNYZ5d1jrs9fue3lI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5e546a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqiaapbolVfMMUYI0ib8ia2Tib5BpOk9j7YGggribDcncrHRIhibIraw64f8icfWdicSrZS6pmBa7ohshBfOAUxgmz6ZhkNicMNChzaz66c%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=acc98126&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqtCJxelvJpo8AQmdxxmXiag8mVxjooNuEplw0PkJS58UIohucjFm5ODlMq41Z0atyCZNeINXZBbkf6YO82Zqm4iaGnjMVPic48ibs%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5e546a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqiaapbolVfMMUYI0ib8ia2Tib5BpOk9j7YGggribDcncrHRIhibIraw64f8icfWdicSrZS6pmBa7ohshBfOAUxgmz6ZhkNicMNChzaz66c%2F640%3Ffrom%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=53fc78d6&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA4MTQ4NjQzMw%3D%3D%26mid%3D2652815292%26idx%3D1%26sn%3De2d39b4e9019d90de6cdefabc6a8d636)
