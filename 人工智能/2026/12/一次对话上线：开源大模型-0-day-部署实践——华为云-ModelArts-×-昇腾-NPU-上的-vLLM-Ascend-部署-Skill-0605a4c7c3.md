---
title: "一次对话上线：开源大模型 0-day 部署实践——华为云 ModelArts × 昇腾 NPU 上的 vLLM-Ascend 部署 Skill 工程落地"
source: "CSDN"
category: "人工智能"
score: 72
published: "2026-12-01T15:08:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839291&idx=1&sn=5987604471191aa9cd822f14c57f3e9d"
tags: ["ModelArts", "vLLM-Ascend", "部署Skill"]
---

# 一次对话上线：开源大模型 0-day 部署实践——华为云 ModelArts × 昇腾 NPU 上的 vLLM-Ascend 部署 Skill 工程落地

华为云ModelArts团队开源部署Skill，将昇腾NPU上vLLM-Ascend的开源大模型适配上线流程压缩至70-100分钟。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839291&idx=1&sn=5987604471191aa9cd822f14c57f3e9d)

## 内容

CSDN 2026-12-01 15:08 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=711549f9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FS1iaf4GgGjEyTRRo7W98ibibrhZ833icLuSLokqKg0hHk4crH8LzN7hUYJelCtjsr06xYvMqibicb1LqriaGficX3tbicJpGBmtVd6SH4wBQl4wDP46I%2F0%3Fwx_fmt%3Djpeg)

部署能力由此脱离个人记忆，转化为团队可复用的工程资产；每一次新排查出的报错都可以通过补充校验规则回流进知识库，让最新开源模型的适配验证真正做到当日可测。

【CSDN 编者按】 点击底部阅读全文，查看完整项目实践文档。

本文详解华为云 ModelArts 与昇腾 NPU 上的开源大模型 0-day 部署 Skill，通过四层架构、三种拓扑映射、28 项本地硬性自检与双通道部署，将传统数天适配压缩为一次对话闭环上线。

标签：ModelArts、昇腾 NPU、vLLM、大模型部署、AI Agent

作者 | 华为云 ModelArts 团队 

出品 | CSDN（ID：CSDNnews）

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fdcca2ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEwGhszj4icRxXMhxWvxicYYNPkaZV0teraIFuSRh3NkrSZHHtoSIichE9dyia89d9XRo5B6dtWibR1cedpgNGxjQGrlickgQOlHXbaWY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

当GLM、Qwen、DeepSeek、Llama 等开源大模型进入周级迭代节奏，企业 AI 基础设施团队面临的最大阻力，往往不再是算力供给本身，而是“模型已经发布，部署脚本却还在排期适配”的工程适配延迟。

尽管社区适配工具不断迭代优化，但从翻阅模型文档到真正拉起一个可调用的云上在线服务，一线工程师依然要跨越一段漫长的适配过程。

问题出在工程链路的长与碎。同一个开源模型系列往往分化出 BF16、W8A8 或实验分支等七八个变体，权重格式、容器镜像标签与启动参数各不相同，选错一项就得重头再来；单机、多机与 PD 分离三种形态各有适用边界，节点数、卡数与并行度需结合显存精确推算。更棘手的是平台适配差异大——技术文档给出的往往是裸机命令，迁移到云上平台后，还必须应对服务端口对齐、健康检查探针策略、rank table 角色判定、多网卡绑定与实例启动顺序等大量硬约束。叠加权重上传OBS、镜像转存 SWR、接口参数校验以及失败后的日志排查，传统手工模式下上线验证一个新模型通常耗费数天乃至一周；而在引入本文介绍的部署 Skill 后，全流程（不含模型权重与镜像下载）可收敛至 **70~100 分钟**，其中大模型首次启动（含torch.compile 编译与昇腾 ACLGraph 图捕获）约 10~20 分钟，大幅压缩了重复排障时间。

仔细拆解这些工作可以看到，无论模型如何迭代，从选型核算、资源准备到脚本改写、服务创建与可用性验证，整套工程步骤高度固定，端口、探针、显存推导等平台约束也几乎都有唯一标准答案；真正因场景而异、需要人工拍板的，只是少数业务取舍。顺着这一规律，华为云团队将“确定性规则”与“业务判断”剥离，把组织级部署经验沉淀为 AI Agent 可执行的工作流技能——**huawei-cloud-modelarts-vllm-ascend-model-deploy**（下文简称部署 Skill），推动开源大模型在 ModelArts 与昇腾 NPU 上的适配验证从“排期开发”走向“当天验证（0-day）”。

**获取与安装方式：**在华为云 Skill 广场搜索 huawei-cloud-modelarts-vllm-ascend-model-deploy，支持三种方式快速启用——直接从 Skill 详情页进入华为云 AI Shell 自动安装（也可从“开发者 > AI 开发者空间”进入手动安装）、在本地 Agent（如 OpenCode、OpenClaw、Hermes）中安装，或在 ModelArts Notebook（JupyterLab → ModelArts Launcher > AI Agent > OpenClaw）中一键部署。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2c5b48b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QuwjkSP1G6wEJHaJCLTONqlcQexqRgJcIICxofIOJs6B6tWBfibb7now%2F640%3Fwx_fmt%3Dpng)

**不做“万能脚本”：以四层架构与三条原则确立工程边界**

尝试部署自动化时，不少团队习惯编写一个塞满条件分支的“通用万能脚本”，试图用环境变量同时兼容单机、多机和 PD 分离所有拓扑。但在实际运行中，不同部署形态的端口分配、探针路径与主从拉起方式差异极大，运行时分支一旦膨胀，排查隐蔽报错的成本反而高于手写脚本。

部署Skill 采取了分层解耦的设计思路，通过决策层（L1）、资源准备层（L2）、产物生成层（L3）与部署验证层（L4）四层流水线建立清晰分工：上层只负责在计划阶段确定方案，下层只管按既定方案生成确定性产物，任何一层都不越权替上层做猜测，如图 1 所示。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dbbb2d5a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEyzffoWHSiacM8qiaN5U8E12nwrq8v0bFwbvib4CVmlBUEq0kP89nNC4fickh2d1Y6tXANfSgp1pygyqTs1eVdacdw1s74gwZBFwAY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 1 部署Skill 四层架构：L1 负责计划期决策，L2 完成权重与镜像准备，L3 负责确定性产物生成，L4 提供API 与控制台双通道

围绕这套四层架构，整条流水线确立了三条强制性的工程原则。

### 1.1 拓扑处理：决策前置、产物专用

部署形态属于计划期决策，而非运行时分支。一旦确认部署形态（单节点、多节点或 PD 分离），系统直接从模板库调取对应拓扑的专用启动脚本，脚本内部不再保留形态切换逻辑，而是精准锁定端口默认值与探针策略，从根本上避免复杂度失控。多机形态中的实例序号与 PD 形态中的节点角色由 ModelArts 平台注入，属于拓扑内部的实例属性，不破坏模板的单一职责。

### 1.2 参数配置：确定性取值必须溯源

镜像标签、张量并行度（TP）、启动参数、端口映射乃至探针重试阈值，凡是存在唯一标准答案的配置，必须直接从vLLM-Ascend 官方模型适配文档（<https://docs.vllm.ai/projects/ascend/>）或 Skill 内置知识库中提取，严禁 Agent 凭经验猜测。

以健康检查为例，如果任由 Agent 凭通用开发经验或旧记忆生成配置，很可能会套用 Kubernetes 默认的 3 次失败阈值，或沿用旧版教程里的 probe.sh 脚本名；但在 ModelArts 大模型推理场景下，大模型首次启动需完成权重加载与计算图编译，按技术文档与知识库规则，健康检查需统一配置为**启动延迟 300 秒、检测周期 60 秒、失败容忍 300 次**，部署超时设为 deploy\_timeout\_minutes=300，且探针脚本须统一为health\_check.sh，避免容器尚未加载完权重即被误判故障而反复重启。若官方文档临时不可达，流程会按排查证书与网络问题、请求用户提供官方页面、明确披露不确定性的顺序降级，绝不用论坛零散帖替代官方依据。

### 1.3 业务拍板：关键决策交互式确认

模糊的模型名选型、量化版本、TP 档位、部署形态以及是否由系统代推镜像，一律通过交互式问答组件交由工程师点选确认；遇到标注“实验性支持”的模型还会触发二次风险提示。大模型部署中的绝大多数返工并非技术不可行，而是执行层误猜了研发意图——把决策点显式前置，等于把返工成本从云端排查前移到开工前的一次点击。

在交付落地上，上述四层架构进一步落地为标准化的六步主流程（如图 2 所示）：L1/L2 对应步骤1~2（模型权重与镜像准备），L3 对应步骤 3（模板填充与 28 项本地自检），L4 对应步骤4~6（双通道服务创建、运行状态轮询与 OpenAI 兼容接口可用性验证）；任一环节出现异常，流程均会回流至诊断修复闭环。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=510a35cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEzOibvIPeLtgwVgicwTZ9bFQDebLzmVshIKpH3Lh5ricbyaptVatWY9nBK1QUeiaUbicG2Uz5enfiaVBWXOZHlWZyXI1qupueSgSx3kQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 2 Skill 六步主流程：覆盖模型权重、部署镜像、脚本准备、在线部署、就绪验证与调用验证闭环

![](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839291&idx=1&sn=5987604471191aa9cd822f14c57f3e9d)三种拓扑统一映射：把社区形态装进 ModelArts 推理单元

vLLM-Ascend社区对大模型的分布式启动提供了多样化配置。为让云端算力调度保持规整，部署 Skill 将社区拓扑统一收敛为单节点、多节点与 PD 分离三种形态，并全部映射到 ModelArts 的**单部署单元**体系内。需要明确几个核心概念的关系：**1 个部署单元**代表一个完整的在线服务副本，内部可包含 1~3 个**推理单元**（分别对应 group 0 / 1 / 2），每个推理单元按配置拉起对应数量的**实例**（单节点形态下 1 个推理单元 = 1 个实例）。由此，代表高可用能力的副本数与代表单副本算力的实例数实现正交解耦，三种形态的核心差异见下表。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8d0564ec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEzH7C9g02DM4AXZklg9icA3iaYk92gyzQaPcC2CwryJ0H6Lc7BVKFzibCRYITicvCaKIuWgHvic1nnJsyWHd7pGz4zlzl34FObuzPXY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 2.1 单节点部署：中小模型与快速验证首选

在中小模型或快速原型验证场景下，单节点部署结构最为紧凑。整个服务只配置 1 个推理单元（即 group 0，1个实例）。容器内通过 8080 端口拉起推理服务并探测本地健康接口，链路最短、稳定性最高，如图 3 所示。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c2ceaa3c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEzKOUVPX4vQLrLN5MzYsQFa2Wx1ib9EB5u5uic9wzfZia19KCSiaQxcmIpF10LlkB27Pfq90lzqjAV5FjH2tE80ReUQyfoJTuDPicF0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 3 单节点部署结构：1 个推理单元承载全部流量，权重挂载或提前预热，代码挂载

### 2.2 多节点部署：master/worker 主从与流量收口

当模型参数规模超出单台服务器显存上限，或需要借助数据并行（DP）提升并发吞吐时，便进入由 master 与 worker 构成的多节点部署（如图 4 所示）。这一形态也是人工迁移裸机文档时故障率最高的环节。依据 ModelArts 新版在线服务架构约束，所有外部请求均发往第一推理单元（group 0），因此架构上必须将 group 0 固定为实例数等于 1 的 master 单元，负责对外承接流量；其余 N-1 个节点归入 group 1 作为 worker 单元，以无头模式（--headless）启动，不监听外部 API，专职分摊分布式计算。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2d06a0d3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjExiaHq2ofYbxnGGIjepOKXPzC7zkuRd36yhrDO9MCRajcIBzo6IQ8JhplCnDsXXehDuTBDZDoaibLpprjjnibCN95d0KRFqKenskc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 4 master/worker 多节点结构：group 0 的 master 独占请求入口，worker 以无头模式加入同一 TP/DP 域

直接套用裸机脚本进行多机部署，通常会连续遇到三类典型故障：worker 误判身份抢占 rank 0 导致初始化停滞、worker 缺少本地对外端口导致健康检查持续失败，以及多网卡环境下集合通信走错平面引发 HCCL 建链超时。部署 Skill 在多机模板中把这三个隐患一并前置消除：脚本通过解析平台注入的全局 rank table 并比对实例 IP，动态判定主从角色与数据并行起始位次；所有 worker 探针统一探测 master 的健康接口，将其就绪状态锚定在主节点可用性上；通信层按实例 IP 反查真实网卡名完成 HCCL 与GLOO 绑定，并开启 ModelArts“超节点亲和”（超节点亲和组实例数 = N），确保跨节点实例落入同一超节点以发挥稳定的 RDMA 网络带宽。

### 2.3 PD 分离部署：三角色协同与 group 0 铁律

面向 DeepSeek 这类超大规模模型，算力密集的 Prefill 与访存密集的 Decode资源诉求截然不同，PD 分离部署成为提升集群利用率的关键路径。vLLM-Ascend 社区将该架构拆分为 Proxy、Prefill 与 Decode 三类角色，并通过 Mooncake 实现 KV Cache 传输，如图 5 所示。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d288e31f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEy9ibV4sllUvJUG1pXxBHycWSS5oicW0slhKPJUNyHNiccSCtuWXwMkrE3JBCLYnx1hFNuTmiaIicnqQMQibyae2gic4SXHOL8ic3kRiav0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 5 PD 分离三角色与 KV 传输：group 0 为 0 卡 Proxy，group 1 与 group 2 分别为 Prefill 与 Decode，KV 经 Mooncake 由 Decode 侧拉取

对应到 ModelArts 平台，单个部署单元包含 3 个推理单元（分别对应 group 0 / 1 / 2）：group 0 固定放置 1 个不消耗 NPU 算力的 Proxy 请求编排器（专属池配置自定义 0 卡规格，公共池选用预置 CPU 规格），group 1 放置 Prefill 单元，group 2 放置 Decode 单元（监听 7100 端口）。三者共享代码目录，依托平台注入的 VLLM\_ROLE 环境变量各司其职。推理请求先由 Proxy 发往 Prefill 完成首字计算并返回 KV 元数据，再由 Decode 侧通过 Mooncake 主动拉取（pull）KV Cache 完成后续生成，Proxy 全程不承担数据面转发压力。在拉起时序上，系统严格锁定 Prefill → Decode → Proxy 顺序启动——确保后端 Prefill 与 Decode 就绪后再开放入口，避免 Proxy 提前启动引发健康检查失败，同时将 kv\_port 刻意避开 Mooncake 传输层的随机端口区间。

由此凝练出一条面向 ModelArts 的拓扑规则：**group 0 绝不能放置 worker 或 Decode 实例**，必须为对外承接流量的 master 或 Proxy。违背该规则在任务创建阶段不会触发参数报错，但会表现为“服务显示 RUNNING 但所有请求全部失败”的静默故障，线上排障代价极高。

![](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839291&idx=1&sn=5987604471191aa9cd822f14c57f3e9d)把踩过的坑前置为强制校验：本地自检、双通道与安全底座

自动化工具能否真正进入工程实践，关键在于能否把配置错误挡在发往云端之前。这套部署 Skill 不仅串联了六步流程，更将真实适配中积累的经验沉淀为 **28 项硬性自检关卡**。

在脚本填充完毕、尚未上传 OBS 之前，流程会先执行本地产物自检，建立“不带着问题上云”的第一道防线。可用性硬检查重点核验启动脚本、探针与平台配置三处的端口一致性、只读挂载路径、模板角色匹配度、显存预算（要求单卡显存 × gpu\_memory\_utilization − 权重GB/TP ≥ 1GB）及 rank table 依赖，任意一项未通过即阻断上传并给出修正指引；性能软检查则结合显存占用率与上下文长度给出调优提示，把原本耗时十余分钟的“云端失败—翻日志—改脚本”循环压缩为本地秒级拦截。

在硬件规格与镜像适配层面，高频故障同样被固化为可计算的约束条件与硬性校验。确定张量并行度 TP 时，系统严格求取注意力头数约数、硬件卡数档位、官方文档 TP下限与单卡显存可容纳空间四项条件的交集，凡是导致剩余 KV Cache 空间为负的档位一律直接剔除；面对昇腾 950DT 与 950PR 等细分型号在单卡显存与启动参数上的差异，计划期会强制拆解核对。拉取容器镜像时强制校验 ARM64 架构以杜绝指令集不兼容错误，社区同时提供多种发行版标签时默认选用适配资源池操作系统基线的 openEuler 镜像；同时在创建服务的请求体中默认注入异步调度参数async\_scheduling=true，以妥善应对高峰期资源池排队。

在最终上云通道上，Skill 兼顾自动化研发与界面运维两种习惯，共用同一套验证产物。**通道一（API 自动部署）**面向熟悉接口调用的团队，通过脚本直连新版 CreateInferService 接口，利用本地请求体预校验把workspace\_id 顶层字段位置、OBS 委托认证类型agency、300 秒请求超时与标准 http 推理前缀全部对齐，将原本提交后才会触发的 400 参数错误拦截在本地：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=949e5560&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEzSyHK5Fia6OGLiasv6EUM958SYsNnxZkCtRcfE114pt9mibC2ydRXsKeFY65mom7MCXtnun8jgyLLQ8kqHzSQM3n8CFYpJHRQsgc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**通道二（控制台手动部署）**面向习惯界面操作的工程师，遵循 Skill 自动生成的含真实参数值的 9 步控制台清单即可逐项上线：① 创建在线服务 → ② 选择推理单元规格 → ③ 配置镜像地址 → ④ 设置模型挂载 → ⑤ 配置启动命令 → ⑥ 配置环境变量 → ⑦ 配置健康检查 → ⑧ 配置副本数 → ⑨ 确认并提交。同时，新版在线服务支持直接以 SWR 镜像 + OBS 挂载创建，无需预先创建 AI 应用（以当前版本为准）。

安全管控同样嵌入了执行引擎：所有外网请求严格受限于官方与云端域名白名单；用户输入参数在拼接前均执行合法性校验，不会在用户不知情时改写参数；AK/SK、IAM 密码与鉴权Token 严禁回显或落入命令行明文，仅支持环境变量、受限权限文件或标准输入传递；运行期临时文件统一落盘至/tmp 下的独立隔离目录（建议设 700 权限并在退出时清理），确保 Skill 本体环境洁净。

![](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839291&idx=1&sn=5987604471191aa9cd822f14c57f3e9d)一次对话跑通实战：让组织级部署经验持续沉淀

以在昇腾 910B3 资源池（单卡 64GB 显存，本例采用 **TP=4 四卡单节点部署**）部署 Qwen3.8-27B 模型为例（演示模型名与官方技术文档保持一致，实际支持型号以vLLM-Ascend 社区为准），上述工程机制落到开发者面前，只剩四次需要人工参与的业务确认，如图 6 所示。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8819a47d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEyYGHnFHUXiaxicgRl6dtJGicSJialWtpGv8q1TOIy9H1LJDoHzGNY6c51kS3TCZgrJHeOC2ySYHxWRyvfYv4fxktyWrEgBfjhCpX0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 6 一次对话完成部署：从模型选型、TP 显存核算、形态确认到 OpenAI 兼容接口调用验证

在这样的工作模式下，工程师只需完成模型选型、规格确认、形态拍板与资源指定四项判断，其余文档检索、参数推算、模板改写、接口构造与状态轮询均由规则闭环执行。部署能力由此脱离个人记忆，转化为团队可复用的工程资产；每一次新排查出的报错都可以通过补充校验规则回流进知识库，也在快速演进的开源模型生态与华为云 ModelArts × 昇腾 NPU 算力平台之间补上了一条低门槛工程通道，让最新开源模型的适配验证真正做到当日可测。

随着工程实践推进，这套部署 Skill 也在沿着三个方向持续深化：进一步提升官方模型文档的结构化解析精度，减少人工确认项并实现多芯片平台差异参数的自动对齐；将容量规划推导拓展至“PD 分离+多副本”“多机+多实例”等复合拓扑形态，直接输出节点与卡数配置建议；把不同硬件配置下的首字时延（TTFT）、每 token 生成时延（TPOT）与实测吞吐纳入前置基线库，让技术团队在部署开工前便能看清性能与资源账。

**免责声明：**本方案基于 vLLM-Ascend 开源社区提供的模型与镜像构建，聚焦功能验证、技术适配与原型测试场景。涉及正式生产业务的高可用容灾、安全合规、可观测性与运维管控要求，请勿直接将本方案用于业务生产；模型具体能力与推理表现取决于对应开源社区版本。文中模型名称、规格、路径与参数均为脱敏演示示例，实操请妥善保管 AK/SK 与鉴权 Token，切勿在公开渠道泄露。

### 参考资料

1. vLLM-Ascend 官方模型适配文档：<https://docs.vllm.ai/projects/ascend/>

2. 华为云最佳实践《使用 Skill 部署 vLLM-Ascend 开源社区模型到 ModelArts》：<https://support.huaweicloud.com/bestpractice-modelarts/modelarts_10_0080.html>

3. 华为云 ModelArts 新版在线服务部署指南：<https://support.huaweicloud.com/inference-modelarts/inference2.0-modelarts-0004.html>

4. 华为云 ModelArts API 参考概览：<https://support.huaweicloud.com/api-modelarts/modelarts_03_0002.html>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c0e3d06&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FPn4Sm0RsAujJIy4Pr5C99icC8X4yWM0KdBJGNjIoTuEAHjXmjto5Z95F6TrT5rlpwauyNsmKdnLHHayQsibI21Nw%2F640%3Fwx_fmt%3Dgif)

[阅读原文](https://support.huaweicloud.com/bestpractice-modelarts/modelarts_10_0080.html)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=da12e5a3&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMDY1NDgyOQ%3D%3D%26mid%3D2247839291%26idx%3D1%26sn%3D5987604471191aa9cd822f14c57f3e9d)
