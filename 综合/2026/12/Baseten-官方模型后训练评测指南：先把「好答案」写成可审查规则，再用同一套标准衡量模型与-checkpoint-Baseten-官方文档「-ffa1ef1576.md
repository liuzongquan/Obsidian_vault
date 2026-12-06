---
title: "Baseten 官方模型后训练评测指南：先把「好答案」写成可审查规则，再用同一套标准衡量模型与 checkpoint\n\nBaseten 官方文档「Evaluate a model」把模型评测放在 po..."
source: "meng shao(@shao__meng)"
category: "综合"
score: 78
published: "2026-12-06T17:10:31+08:00"
link: "https://x.com/shao__meng/status/2129503742898680065"
tags: ["Baseten", "模型评测", "LLM裁判"]
---

# Baseten 官方模型后训练评测指南：先把「好答案」写成可审查规则，再用同一套标准衡量模型与 checkpoint

Baseten 官方文档「Evaluate a model」把模型评测放在 po...

解读Baseten官方后训练评测指南：先写成可审查规则、按组切分数据、用代码与LLM裁判分层评分。

[阅读原文](https://x.com/shao__meng/status/2129503742898680065)

## 内容

Baseten 官方模型后训练评测指南：先把「好答案」写成可审查规则，再用同一套标准衡量模型与 checkpoint  
  
Baseten 官方文档「Evaluate a model」把模型评测放在 post-training 流程的前半段：先定义质量、冻结 holdout、给现有模型打分，再决定要不要训、训出来的 checkpoint 能不能上线。总览里它对应七步路径的第 2 步「Define what a good answer is」；上游是 Decide whether to post-train，下游接到选底座、选 SFT/RL，以及最终 Ship。文中以一家支付 API 公司的工单摘要工具为贯穿例子：现有系统用 GLM 5.3，产出含 summary 与 sev1–sev4 的 JSON；团队想知道更便宜的 GLM 5.3 Flash，或自训小模型，能不能扛住同一任务。  
  
[docs.baseten.co/post-training/…](https://docs.baseten.co/post-training/evaluate#write-down-what-a-good-answer-is)  
  
# 先写清什么算好答案  
  
文档的核心判断很直白：质量要落成审查员能对单条输出执行的规则，写成「触发条件 + 必做行为」，不要写成形容词。  
  
「摘要要准确」不如写成「摘要里出现订单或请求 ID，该 ID 必须出现在工单里」；「抓住关键细节」要落到「点出受影响服务、错误与客户影响」；「不要夸大原因」要写成「商户只是猜测时，摘要须标明那是猜测」。规则优先从已有材料收集，信任度从高到低：1. 系统提示与文档里的 must / must-not；2. 模板与 schema 的字段、格式、枚举；3. 生产输出里的稳定写法（只描述现状，不等于正确）；4. 升级与纠错记录——一条「别再这么干」往往压过成百条惯例。  
  
也要写清什么算可接受，避免评测惩罚合理输出。示例里，工单改写可以，省略工程师不需要的背景也可以。两条真实升级推动了规则：一条摘要捏造订单 ID，工程师空找一小时；另一条把商户猜测写成诊断。于是规则按可计分方式归类：valid\_json、length、ids\_from\_ticket、severity 用代码；grounded、coverage 交给裁判。业务方还要排失败优先级，虚构 ID 或事实会在事故中误导人，所以 ids\_from\_ticket 与 grounded 重于 length。没有已核验的参考摘要时，不要拿未检查的生产输出当地真理；裁判应对照工单与规则打分。  
  
# 数据切分与评分管线  
  
按组切分，不要按行：训练池、调规则与裁判的 dev、只用于最终候选对比的 holdout。工单例子里「组」是商户账号，避免同账号跨边导致评测变成背题。示例 134 条合成工单、40 个虚构账号，按账号哈希与固定盐切开后约 37 / 32 / 65；盐与 holdout 哈希要与每次分数一起记录。通过率不确定度约 ±1/√n；发布决策更宜用 300 行以上。同批对比时，只有双方分歧行才有信息量。  
  
能确定性判的规则先写代码：合法 JSON、字段、字数、标签、从输入抄来的 ID。格式与任务正确性分开报；一条总分会掩盖「哪项变好、哪项变坏」。代码判不了的再用 LLM 裁判，且一轴一提示、默认 pass/fail、写清边界、先推理与证据再裁决；裁判选与待测模型不同家族，示例用 Kimi K3 评 GLM。  
  
# 校验裁判，再比基线与 checkpoint  
  
裁判本身是测量仪器，上线前在 dev 上测四件事：1. 已知好/坏/空输出的三种行为；2. 多次重放的稳定性（如 Cohen's kappa）；3. 在已通过样本上植入违规，看是否抓得住；4. 与人标注的一致性。示例里收紧 grounded 边界后，三次重放一致率约 90%、kappa 约 0.92，并抓住全部 20 条植入违规；改规则等于换评测版本，候选须重打。  
  
holdout 上先比现网模型、更便宜候选与最强可调用模型。示例中 Flash 裸跑因 Markdown 代码围栏导致 valid\_json 大跌；打开 JSON mode 后格式对齐，但 grounded 仍波动，37 条 holdout 不足以定论。经验阈值是 wins−losses 大于约 2√(wins+losses) 才粗看像信号。checkpoint 经部署打分（含 chat template），再与要替换的模型做同样的胜负对比，并按 sev1 等切片拆开；发布门槛由任务定，例如 grounded 与 ids\_from\_ticket 不回退、sev1 严重度至少 95% 正确。holdout、检查、裁判提示与裁判模型全程锁定。

![Tweet Image](https://pbs.twimg.com/media/HY2EW67aUAAa7Ax.jpg)

💬7🔄0❤️5👀564📊8
