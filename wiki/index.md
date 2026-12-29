# Wiki Index

## Generated
<!-- openclaw:wiki:index:start -->
- Render mode: `native`
- Total pages: 189
- Claims: 0
- Sources: 29
- Entities: 42
- Concepts: 40
- Syntheses: 6
- Reports: 10

### Sources
- [Shotcut：剪映的开源替代，但替代的是「价格」不是「省事」](entities/shotcut.md) — 「Java基基」介绍（2026-10-24）：`mltframework/shotcut`，**C++ / GPL-3.0**，核实 **⭐15,642 / fork 1,563 / 44 open issue**，**2012-04-23 建库**，推送 2026-11-04；版本号 `26.9.27`＝2026-09-27。设计核心：**一切效果皆滤镜**（文字=Text: Rich、裁剪=Crop: Source、抠像=Chroma Key: Advanced、防抖=Stabilize、调色=3-way wheels/3D LUT），统一参数、可关键帧、可存预设；例外是转场/轨道混合/导出预设。**时间线无「导入媒体」**，拖进轨道即剪，工程是 XML，可混分辨率与帧率、4K–8K、帧精确。**预览侧降级**：代理编辑 + 预览缩放，导出回原素材；HDR 10-bit 端到端 / HDR10 / HLG / GPU 16 位浮点。缺**模板市场、一键成片、移动端、云端协作**——正是剪映最擅长的。GPL-3.0 有传染性；中文翻译不全；不建议自行编译（MLT+Qt6.4+FFmpeg）。⚠️ 原文约一半是社群广告 `#Shotcut #剪映 #视频剪辑 #GPL-3.0 #MLT #FFmpeg #跨平台 #HDR #代理剪辑`
- [Anthropic 的 Agent 记忆实验：Wiki 与原文检索要一起用](topics/anthropic-components-of-agent-memory.md) — DataFunTalk 解读（2026-11-09）Anthropic 官方研究《The components of agent memory》（2026-11-06，已核实可访问）。实验：**Stainless 约 4.2 亿 Token 语料**，Opus 5 用 **128 个会话**搭出按主题链接的 Wiki（共享日志、合并重复、回原文核对）。25 题、按评分项覆盖率算：**只查 Wiki 48%（2 轮时仅 13%）／只搜原文 53%／两者合用 61%**，且合用每题**少用约 2 万 Token**。原因：写摘要时不知道下位读者问什么，未写入的规则只能回原文找；但 Wiki 给出更准起点、减少盲目搜索。任务相关：并购多文档综合 **87% vs 73%**，单文档关键词定位无增益。成本：省的是答题阶段，128 轮建库与修订要摊销，**重复问同一批资料才划算**。错误案例：《宝可梦 红》把中心记反→信任笔记→单向台阶掉三次→未到下一城；修复机制 **dreaming**（会话记录只读输入，子 Agent+Orchestrator 整理，产出不改输入）。压缩边界：多 Agent 写同一张表→41/57 项（漏细节+互相覆盖）；改为**每份合同一页 + 关键条款保留原句**→57/57 ⚠️ 两处改动同时生效，归因未拆开。判据：流程可摘要，**判定性条款须逐字 + 出处/版本/生效日/条款位置** `#Agent记忆 #Anthropic #Wiki #dreaming #上下文工程 #Token成本 #记忆纠错 #企业知识库`
- [ArtCraft：给艺术家用的 AI 图像/视频「IDE」](entities/artcraft.md) — 核实（**Rust + React/TS，Apache-2.0 双许可，⭐39,773 / fork 6,242 / open issue 682**，创建 2022-03-31，v0.41.1 于 2026-11-07 发布，仓库 ~1.37 GB）。**不做模型，做「生成前先把画面搭出来」的工作台**：2D 图层合成 + **3D 布景/景深** + Image to Location（同场景多机位）+ Image to 3D Mesh + 角色一致性。**62 个模型目录**（图像 16 / 视频 25 / 音乐音效 5 / 3D 网格 11 / 世界与高斯泼溅 5），外部供应商含 Grok、Midjourney、Sora、World Labs。**技术栈**：Tauri 2.6.2 + React（Radix/dnd-kit/preact signals/sparkjs），另有 `artcraft-native` **纯 Rust egui 0.36（no Tauri, no webview）** 并行开发 → 正在把外壳换成原生；3,261 个 .rs / 1,659 个 .ts(x) / 7,327 文件。**下载量**：Windows exe 818,687、macOS dmg 272,422。⚠️ 682 个 issue 积压、双 UI 过渡期、**仍依赖官方云服务**（Roadmap 自己说要移除）、62 模型长尾维护成本高 `#ArtCraft #AI视频 #图像生成 #IDE #Rust #Tauri #egui #3D合成 #高斯泼溅 #多模型聚合`
- [SAG2：不建向量库、不调模型建库的本地知识库](topics/sag2-keyword-multihop-retrieval.md) — 「袋鼠帝」实测（2026-11-06，26 图）：**建库不调模型、不做 embedding、不要向量库**，直接对原文建 **BM25 倒排索引**；语义判断交给 **Jev**（只回判断+分数），多跳靠「关键词→段落→新关键词」循环现找。数据（自报）：11,656 段建库 **4.57 小时 → 2.36 秒**（约 7,000 倍）、Token **2,826 万 → 0**；MuSiQue Recall@5 **80.68%**（+15.55pt vs HippoRAG 2）；EnterpriseRAG-Bench 51 万文档建库 **8m32s**、Recall@10 **81.10%**；三数据集 8 项指标第一。桌面端 **SAG Wiki**（Rust / MIT / ⭐157 / 13–18 MB）加文件夹即建库、增量更新、支持音视频。作者四组实测：383 篇公众号、10 万维基词条（李白↔爱因斯坦靠林庚串起，原生模型靠刘慈欣作品）、26 份半导体研报（3 次 vs 11 次工具调用命中 Nanics）、代码排错（144s→95s）⚠️ 局限：多跳依赖词面重合、语义泛化弱、强依赖 Jev、评测均为自报 `#RAG #SAG2 #SAG-Wiki #BM25 #多跳检索 #Jev #本地知识库 #倒排索引 #增量更新`
- [OpenBot：把 Codex 与 Claude Code 组成协作团队](entities/openbot.md) — AG雷达介绍（2026-11-04）：本地优先桌面工作台，**不生产 agent，而是给你已在付费的编程 agent 加一层调度**——每个 agent 有名字/指令/独立工作区/消息队列，可互发消息、交接任务、互相审查、传文件；忙时排队，可暂停恢复取消。**换模型不换人**：Claude↔Codex 切换后工作区与对话保留，额度用完/服务过载可自动切备用并留切换记录。支持 Codex/ChatGPT、Claude Code、Gemini、Grok、Cursor、Cline、OpenCode（免账号）、Ollama/LM Studio、ACP（Goose/Qwen Code）。核实：**TypeScript，⭐5,426 / fork 553**，创建 2026-08-12，**5 天发 5 个版本（v0.56→v0.60）**；许可 **PolyForm Noncommercial 1.0.0**（GitHub 标 NOASSERTION）——个人非商业免费，**商用需单独授权**。限制：agent 以完全访问权限运行、不逐步确认；不是离线产品（请求仍发往服务商）；迭代极快 `#编程Agent #OpenBot #Codex #ClaudeCode #多Agent协作 #本地优先 #PolyForm #任务队列`
- [Remotion：用 React 写视频（但不是开源软件）](entities/remotion.md) — 代码视频事实标准，**TypeScript**，⭐**70,573** / fork 5,809，创建 2020-06-23，当日仍在推送。**关键：GitHub license 字段为 NOASSERTION，实为自定义「Remotion License」——source-available 而非 OSI 开源**：Free License 仅限**个人 / 员工 ≤3 人的营利组织 / 非营利 / 纯评估**（可免费商用、可改源码）；超出规模须买 **Company License**；**明确禁止**拿它做衍生品去卖/租/再授权（挡住「基于 Remotion 做 SaaS」）。**5.0 将调整许可条款**（PR #3750）。与 HyperFrames：同为 headless Chrome + FFmpeg，差别在 React 组件 vs 纯 HTML、需打包 vs 无构建、Lambda 更成熟、许可更严 `#Remotion #代码视频 #React #许可证 #source-available #商业授权 #Hyperframes`
- [代码视频 vs AI 视频：Hyperframes 与 Remotion 实测](topics/code-video-hyperframes-vs-remotion.md) — 腾讯云社区·月鹿造物实测（2026-09-08，7 图）：同一输入（Lovart 官网）跑四方案——**Vidu** 画面好看但中间 5 秒与产品无关；**剪映 AI** 产出「AI 工具通用模板」；**Hyperframes**（HeyGen 开源，纯 HTML 单文件 + 14 个 skill）像 PPT 但**每帧都是真实功能**；**Remotion**（React）做出真正「视频感」，文件体积是前者 8.5 倍。核心洞察：**两者不在一个赛道**——代码视频的杀手场景是「同一套模板 + 不同数据 = 十万个视频」（GitHub Unwrapped、马拉松个人视频、Amex 打开率 10 倍、数据可视化动画），AI 视频擅长凭空造画面。HeyGen 自造原因（README 原文）：AI 写 HTML 比 React 自在（语料多）+ 想做拖拽编辑而 Remotion 每次要重新打包。⚠️ **我核实后纠正原文**：Remotion 实为 **⭐70,571**（非 47k）、创建 **2020-06**；`heygen-com/hyperframes` **Apache-2.0**、**⭐78,566（已超 Remotion）**、创建 **2026-03-10**（非「2026 年 4 月、一个多月」）→ 原文「Remotion 靠生态碾压新人」的解释站不住 `#代码视频 #Remotion #Hyperframes #HeyGen #Vidu #剪映AI #AI视频 #批量个性化 #AgentSkills`
- [工作记忆的分裂吸引子：一半管记什么，一半管何时记](topics/nature-working-memory-split-attractor.md) — 「Brain博览记2026」解读 Nature 论文（2026-10-07，8 图）：果蝇中央复合体扇形体里，h∆K 与 PFG 结成环状复馈，气味写入一个活动「凸包」，保持航向期间持续、偏离时消失。核心解法是**分裂吸引子 + 去抑制门控**：**慢兴奋**（胆碱能 FB6A/D、PFG、5-HT ExR3）让稳定持续活动的参数域大幅扩张、且小幅调参就能平滑改变「记多久」；**快抑制**（FB5V/FB6M，可被 picrotoxin 翻转）负责快速开关。转弯时 PFG 保持低幅 bump 跟随罗盘（旋转增益≈1），h∆K 沉默；解除对 h∆K 的抑制，复馈立刻把当前航向锁成高幅 bump（像锁存器），连续两次去抑制可先后写入两个目标。在体成像证实 FB5V 是「刹车踏板」：紧张性放电、气味时被抑制、角速度正相关、大转弯(>130°)飙升。结论：**内容由 PFG 携带，写入时机由 h∆K 的抑制决定**，作者推测这是复馈回路兼顾稳定与灵活的通用解 `#神经科学 #工作记忆 #果蝇 #中央复合体 #吸引子网络 #去抑制门控 #钙成像 #连接组 #Nature`
- [Replica：给 AI 套上设计规范，生成对齐产品体系的界面原型](topics/replica-design-system-prototype.md) — 「梁記士多」解读（2026-10-29，3 图）：GitHub 10-28 开源 **Replica**（GitHub Design 出品，**MIT**，TypeScript；核实 ⭐163 / issue 15，10-15 建仓今日仍在推）。核心命题：AI 界面「能看但不像你家产品」，因为模型不知道你的圆角、间距、空状态、文案调性 → **把设计系统前置为生成约束**，而不是靠提示词调审美。四件事：用你的设计系统做原型 / 自然语言出可交互结果（画布在 Copilot 对话旁）/ 发布到**自托管 Hub** 收反馈 / MIT 可改造；四件套 Starters + 插件 + Hub + build action **可拆开用**，本地路径不需要 Docker、域名、甚至不需要 GitHub 仓库。**最关键一步 `/setup-skills`**：喂产品文档/设计系统文档/组件 token 包 → Copilot **起草指导 → 人审核 → 单独授权落盘**；官方直言「没审核的指导只能探索 starter」。这条「先起草、再审核、再授权」把 AI 产出变成**要走审批的产物**，而不是直接进仓库的改动。示例 prompt 是一份「**给 agent 的施工合同**」：先说交互与边界状态（空结果/清除搜索）→ 约束隔离（单独分支、不动默认分支）→ 禁外溢（不推送不发布）→ 动手前确认基线已提交 → 提交前必问。局限：强依赖 Copilot、仅 macOS/Linux、**「像你们家产品」是概率非保证**、Hub 运维（通配子域 HTTPS / GitHub App / 备份）不轻、MIT 只管代码不管模型与文档分发；三个坑＝规范没写成文本 / 把原型当可上线代码 / 以为 Hub 装完就完事 `#AI原型 #设计系统 #Replica #GitHub #Copilot #规范即上下文 #人审门 #Agent施工合同 #MIT`
- [NVIDIA Auto Ontology：从元数据自动生成本体，创建时间缩短 90%](topics/nvidia-auto-ontology.md) — DataFunTalk 解读（2026-10-24，8 图）：**2026-10-21** NVIDIA 扩展 Agent Toolkit，把开源 **Auto Ontology** 纳入新的 **Agent Knowledge Foundation**；**五个动词** Discover/Ground/Validate/Expose/Learn；技术栈 **FastAPI + Next.js + PostgreSQL/pgvector + NVIDIA NIM**，连 Databricks/Snowflake/PostgreSQL/DuckDB，Docker Compose/K8s；核心洞察：数据库知道 `customer_id` 是字符串、**不知道**它是消费者还是企业客户；销售与财务都叫 Revenue 却口径不同，**系统不能凭字段相似度决定谁覆盖谁** → 语义层必须保留定义/适用范围/粒度/关联路径/物理映射 + **认证标记**。**九个只读 MCP 工具**（search_terms/get_term/get_term_columns/get_term_sql_attributes/get_sql_attribute/describe_table/check_answerable/check_readiness/ask_question），MCP 只是 API 的 HTTP 客户端、不持凭证，**把「Agent 能用什么工具」与「当前用户能访问什么」分开**；`ask_question` **最多返回 100 行**并带 row_count/truncated；⚠️ 「只读」≠无风险——ask_question 仍执行 SQL，账户/行级权限/审计需自配；⚠️ **未配 HashiCorp Vault 时连接对象（含密码）可能明文存 PostgreSQL，Vault 默认不启用**；后端端口不应暴露公网。治理建议**候选/待审核/已认证**三态 + 观察口径冲突率、错误 SQL 比例、可回答率、人工复核投入；**90% 是厂商自测初始建设效率**，未公开测试规模与评价方法。四家对比：Palantir **执行型本体**（Action/Function 连业务流程）、Snowflake Horizon Context（目录+语义视图+血缘+权限）、Databricks Genie Ontology（自动推断+Unity Catalog 人工资产）→ **「NVIDIA 首次自动构建 Ontology」不成立** `#Ontology #本体论 #语义层 #NVIDIA #AutoOntology #AgentToolkit #MCP #知识图谱 #数据治理`
- [Laya：421M 非自回归 System 1 决策模型（Jev 的开源替代）](topics/laya-system1-decision-model.md) — 魔搭 comunidad 推广文（2026-09-21，21 图全本地化）：Convai Innovations 开源，**421M 参数**＝ModernBERT-large（3.95 亿，28 层 / 1024 维 / 16 头 / GeGLU 2624 / RoPE / 8192 ctx）＋决策头；每个选项封成 **[MASK] Token**、`torch.gather` 取位 → 打分 MLP → 带拟合温度 T 的 Softmax；**行动/升级头**＝[CLS] 1024 + 4 特征（max p / top1−top2 / 归一化熵 / K/255）→ [P(act), P(escalate)]；多问题一次前向 ~35ms。**三原语** `choice`/`score`/`noul`，输出空间只有概率与数字 → **结构上不会幻觉、不会坏 JSON**。**RLCD 关键**：交叉熵与朴素 RL 都会把概率推向 0/1 毁掉校准，改用**严格适当评分规则**（对数下限 −9.21 / 球面 [0,1] / 有序 RPS）＋ REINFORCE 组均值优势（G=8 零和噪声，σ 1.0→0.3），监督 CE 损失为零；成本矩阵 act对 +1 / act错 −3 / escalate −0.5 → **自动学出 62.5% 才动手**；多轮用 TD(λ=1.0) 前缀防泄漏；置信度＝1−H/logK。**实测 25,424 题**：P50 **38.4ms**（p95 42.1）vs Jev 平均 400ms／最佳 150ms（号称快 4 倍，对平均值其实 10.4 倍）；10 题批 156ms；任务内宏平均 **83.8%** vs Jev 67.8%；路由 99.1%（ECE **0.009**）；⚠️ **零样本宏平均仅 65.1%、ECE 0.207**（情感评分 36.2%）→ 校准是**任务家族内**性质；选择性自动化：全收 83.8% / 前 80% 89.4% / 前 50% **92.2%**。Apache-2.0，`pip install laya` 0.4.11，仓库 `NandhaKishorM/laya` 已 **⭐33,414**（发文时 2.1k，月增十余倍）`#决策模型 #Laya #Jev #非自回归 #SystemOne #RLCD #概率校准 #ModernBERT #模型路由`
- [Helix Foundry：图 + SQL 自动构建跨源企业本体](topics/helix-foundry-graph-sql-ontology.md) — DataFunTalk 解读（2026-10-18）：HelixDB/helix-foundry **Apache-2.0、TypeScript、⭐1,599**（2026-10-07 创建，极新）。B2B SaaS「Loopwell」把 Stripe/WorkOS/PostHog/PlanetScale/S3 组织成 **11 个数据集**，真实难点不是写 SQL 而是**实体身份识别**（支付邮箱≠登录邮箱、一组织多用户、事件不直连订阅 → 关联错会让**收入重复计算**或把行为归错客户）。**核心设计：确定性程序发现候选实体与关系，AI 只改写描述命名、不决定结构，人确认后才物化**——避免把未核实的 LLM 推断写进业务对象网络；连接器做前置归一化（Stripe→`_id`、WorkOS 保留组织/用户标识、PostHog `distinct ID`）；但 `customer_id` 同名≠同编码体系、邮箱同≠同一法律实体，复杂冲突仍需业务映射规则。架构＝**HelixDB 管对象/边/发布状态 + DuckDB 管 SQL/聚合 + Parquet 存不可变快照**（⚠️ 非统一混合查询引擎）；快照让「同一问题数字变了」可追溯，但 CDC 变更**合并为新的完整快照**而非逐条实时写入；执行安全：独立 Executor 只加载获准快照、禁外部访问/扩展、限**单条 SELECT**、默认 **2 并发 × 512MB**（可磁盘溢写）、凭据隔离。实测（M1 Pro/8C8G）：3 万客户 + 7 万订单 + 6.77 万关系，HelixDB v0.0.12 发布 **~64 秒**；Data Agent（本地 qwen3:4b）：6 次调用/14,516 Token/153 秒 → **32 Customer + 240 Order + 240 关系 + 35 延迟订单**，10 项检查后发布。与 dbt MetricFlow 分工不同：MetricFlow 管 **Entity/Dimension/Metric + JOIN 路径**，Helix 管**跨源对象网络**，「有效客户/退款冲减/订阅归属周期」等**指标治理仍需人工**。边界：单机 MVP、无多租户、不可公网暴露、无写回/分布式事务/分布式计算、大规模分页待完善、**备份恢复脚本未在真实 Compose 验证** `#Ontology #本体论 #语义层 #知识图谱 #HelixDB #DuckDB #DataAgent #跨源数据 #主数据管理`
- [MobileSAM 与 ACE2P：通用分割 vs 人体解析](topics/mobilesam-vs-ace2p.md) — ChatGPT 分析（2026-10-19 经 ego lite 提取）：**两者不是替代关系**——MobileSAM 是通用**交互式**分割（点/框提示，TinyViT，9.66M 参数、官方 12ms/图、≈83/s 理论吞吐，CPU 约 3 秒），ACE2P 是**人体语义解析**（Augmented Context Embedding with Edge Perceiving，自动识别人体部位/服装类别，无需提示）；关键区别：**ACE2P 判断“哪里是裤子”，MobileSAM 精细分割“指定的这条裤子”**；A-CE2P 是 SCHP 论文中对 CE2P 的增强版而非独立体系，SCHP 是可一并评估的替代方案（LIP 20 类）；换裤子推荐 **人体解析 + MobileSAM 精修 + 保护蒙版 + Seedream 生成 + OpenCV 校色**；语义蒙版不能直接当最终生成蒙版（手插兜需保护区）`#图像分割 #MobileSAM #ACE2P #SCHP #人体解析 #电商换装 #蒙版`
- [豆包 Seedream 图生图颜色校正：Lab 色度迁移 + ΔE00 质检](topics/doubao-seedream-color-correction.md) — ChatGPT 方案（2026-10-19 提取，标签 **图像颜色校正**）：核心判断 **Seedream 擅长“视觉自然的颜色融合”，不擅长“商品颜色的像素级保真”**；四个色差根因（生成式重绘/光照适配/参考图理解的是颜色语义/多图参考冲突）；分工：**Seedream 管版型姿态褶皱光照，SAM/人体解析管区域，OpenCV+Lab 管颜色，ΔE00 管验收**；关键原则 **不要直接匹配平均 RGB**（会像整体涂了一层色）→ 商品图均匀受光面料取基准，**主要校 a\*/b\***，L\* 只做受约束中间调调整，Mask 羽化，ΔE00 多区域验收；α 建议从 0.7 起；API `doubao-seedream-5-0-pro-260628`，size 2K、PNG、多图最多 10 张；Java/OpenCV 部署 **4 核 8G、无 GPU**，单任务 130–250MB；只有 SAM 自动分割才需 GPU；先做 MVP 再上分割`#图像颜色校正 #颜色保真 #Seedream #Lab色度迁移 #ΔE00 #OpenCV #Java #电商换装`
- [Seedream 5.0 Pro 清晰度差异与 1.5K 图生图质量评测](topics/seedream-1k-2k-quality-eval.md) — ChatGPT 方案（2026-10-19 提取，标签 **图像颜色校正**）：**1K 与 2K 的差距远大于像素差距**（生成空间/细节表达/生成策略/随机性/参考图利用）；官方实际有 **1K/1.5K/2K 三档，1.5K 与 1K 同价且更优**（建议核实）；六维评测 **区域保持 25% + 商品特征 25% + 视觉自然 20% + 色彩一致 15%（ΔE00）+ 清晰度 10% + 缺陷 5%**，硬性否决项独立；Java/OpenCV 算 保护区 MAE/PSNR、Laplacian 清晰度、Lab ΔE76（生产升 ΔE00）；视觉模型补语义缺陷；验收阈值 综合≥85、PSNR≥35dB、MAE≤3/255、ΔE00≤5；100 组×每档 5 次共 500 张盲评，看**每张合格图成本**`#图像颜色校正 #图像质量评测 #Seedream #1.5K #图生图 #OpenCV #ΔE00 #电商换装`
- [SAM / FastSAM / MobileSAM 三条轻量化路线对比](topics/sam-fastsam-mobilesam.md) — CSDN 综述（2023-10-11，16 图全本地化）：**SAM** 定了“分割一切”但 ViT-H 编码器 **600M+ 参数**，解码器却只有 **<4M** → 瓶颈在编码器。两条正交轻量化路线：**FastSAM 换架构**（中科院自动化所：CNN backbone + 「全实例分割 → 指令匹配」两阶段，point/box/text 三种提示分别走位置/最大 IoU/CLIP 图文对齐，**仅用 SA-1B 的 2% 数据**训练，**提速 50 倍**，代价是边缘不平滑）；**MobileSAM 换编码器 + 解耦蒸馏**（保留原解码器不动，把 ViT-H 知识单独蒸馏进轻量编码器，解决耦合优化效果差的问题，**单卡 <1 天**、体积 **小 60+ 倍**、**~10ms/图**（编码器 8ms + 解码器 2ms）、比 FastSAM **小 7 倍快 4 倍**）。核心洞察：轻量化两条路（改架构 vs 改规模+蒸馏）正交；“解耦”既省算力（<1%）又保兼容；瓶颈定位比压缩技巧更重要 `#图像分割 #SAM #FastSAM #MobileSAM #轻量化 #知识蒸馏 #ViT #CLIP #边缘计算`
- [PilotDeck 2.0：清华开源的智能体操作系统](topics/pilotdeck-2-agent-os.md) — 量子位报道（2026-10-17）：清华 THUNLP + 面壁智能 + OpenBMB + AI9Stars 开源，**以 WorkSpace（工作舱）为基本单位**——每个项目独立文件系统/记忆库/技能集，解决多项目并行时的**上下文污染与串台**；三根支柱：**白盒记忆**（生成→抽取→存储→调用全链路可见，可逐条查看/手改/删除/一键固定，配 **Dream 模式**空闲归纳去重 + **一键回滚**）、**Always-on**（关窗口也继续跑长任务、主动发现候选任务、成果落地为本地文件 + 汇报）、**Smart Routing**（任务难度识别 + 端云协同分层编排，强模型管决策、弱模型干杂活）；数据（厂商自述）：自媒体场景 Opus 4.5 全家桶 $12.58 → 主 Opus+子 Sonnet **$2.83**（省 ~70%），7 个高难任务 Sonnet 4.6 单体 69.1 分/$18.36 → **Sonnet 4.6 主 + MiniMax-M2.7 子 70.6 分/$3.15**（**−82.8%**，即标题「降 83%」），Workbuddy Bench 配 Qwen3.6-35B-A3B 得 **79.1** > Claude Code 77.3；原生 MCP，Web/CLI/IM 三端一致，**AGPL-3.0**，macOS/Linux/Windows + Docker；实测仓库 `OpenBMB/PilotDeck` ⭐4,591（2026-10-16 仍在推送，2.0 于 10-15 发布）`#Agent OS #智能体操作系统 #PilotDeck #清华 #OpenBMB #白盒记忆 #智能路由 #Always-on #工作舱 #Agent记忆 #MCP`
- [Jev 模型：单步判别式决策模型](topics/jev-model.md) — 知乎 @谷粒 万字长文（2026-09-22，13,835 字，无图但有 5 张数据表）：**Jev 是「不生成文字」的模型**——去掉自回归解码循环只做**一次前向传播**，几十毫秒内把输入判到预定义离散标签（`choice` / `score` / `noul` 三原语 + 置信度）；TypeSafe AI，输入 $0.042/M Token、**输出免费**、端到端 70–500 ms，自比 System 1 / System 2 双系统；名字取自**杰文斯悖论**（成本降百倍 → 原本写死 if-else 的地方都接模型）；**技术原理**：末位 Logits 掩码投影 / NLI 交叉编码器两条社区复现，高并发靠 **KV Cache 前缀共享**（一次 Prefill、几十候选共享同一 KV 指针），裸 Softmax 虚高 → 靠 **RLCD 优化 ECE**（说出 0.8 就真对应 80%）；**实测**：0.5B 模型提取 logits **<30 ms**（vs 自回归 1–2 s）；长文本 360→29,835 Token 仅 57.5→218 ms，并发 1→1,500 为 70→610 ms；**六大失败模式**（无思维链/选项顺序偏差/无关项干扰/未校准风险/无文本生成/单步局限）；**四种设计模式**（推测性扇出 / 置信度门控 / 复合评分 / 分层分类）；**生产架构**（混合路由：全量直连 vs 判别前置，月度 $25,200→$5,140.80、−79.6%，P50 1,800 ms→70 ms、−96.1%）；选型四问 + BERT/LLM/Jev 三范式对比表；⚠️ 第三方解读、官方数据未独立验证，**个别引用仓库名查无此库**（实测 GitHub 上 `jev` 相关共 13,604 个仓库，`browser-use/jev-ultrafast` ⭐22,679）`#决策模型 #Jev #判别模型 #System One #非自回归 #模型路由 #模型网关 #KV Cache #置信度门控 #Agent 安全`
- [从本体论到 Fabric Ontology](topics/fabric-ontology-from-ontology.md) — 「Deon的学习小站」4.3 万字长文（三篇 + 四附录），用「连锁奶茶店冷链断裂追责」贯穿：**第一篇**从哲学本体论 → Gruber 定义考据 → 术语表/分类学/本体 → 语义网 RDF/RDFS/OWL/SPARQL 为何败在 "shared" → 知识图谱实用主义转向 → **RDF 图 vs 属性图分叉**（GQL 2024 成 ISO/IEC 39075）→ 为何 LLM 让本体重新重要（**三种失败**：术语歧义/关系臆测/无法解释）；**第二篇**拆 Fabric IQ 三层（OneLake / Power BI 语义模型 / Ontology）、六类 Item、本体是**一层声明**（建它会自动生成 Lakehouse+SQLEndpoint+GraphModel）、**选属性图 + GQL 而非 RDF/SPARQL**、数据绑定不复制源数据但**手动刷新**、一堆硬限制（托管表/禁 OneLake 安全/列名含空格触发列映射/实体类型键静默拦截）；**第三篇**对比 Palantir Foundry / RDF-OWL / Neo4j / 基线 LLM+表结构，并给出「**什么时候不该用本体**」（三跳以上遍历才值 / 外键填充率 <90% 先修数据 / 两周签不下前五个概念就别上）；⭐ 作者自带「**证据边界**」：第 10 章不含性能与 TCO 测量，竞品三列均未实操 `#Ontology #Fabric IQ #语义层 #知识图谱 #属性图 #GQL #Palantir #Neo4j #LLM grounding #选型`
- [KV Cache 机制详解：从 Attention 到四大开源模型架构](topics/kv-cache-mechanism-explained.md) — 「亦行学社」科普长文（1.5 万字 + 28 图）：从 RNN 困境→Attention→Transformer→Q/K/V 一路推到 KV cache 原理与显存公式（`2×batch×层数×KV头数×头维度×token数×字节`；Llama2-7B 每 token 512KB，4096 ctx≈2GB；GQA 比 MHA 省 8 倍），再到**国内四大开源模型架构对比**：DeepSeek **MLA**（压成低维潜向量，KV−93.3%/吞吐+5.76×）、Qwen GQA→**Gated DeltaNet**、GLM MHA→**MLA+DSA**（MLA 省存储 / DSA 省计算，两层正交）、Kimi **KDA+MLA** 3:1 混合；收敛趋势＝「线性注意力混合 + 稀疏 + 长上下文」 `#KV Cache #推理优化 #Attention #MLA #GQA #线性注意力 #长上下文 #显存`
- [顶层本体与行业本体库整理（含开源）](topics/ontology-standards-and-libraries.md) — 「基线沉思」的人工整理清单：从 5 个顶层本体（BFO 2.0/DOLCE/UFO-OntoUML/SUMO/GFO）铺开 W3C 基础设施（OWL 2/RDF 1.1/SKOS/PROV-O/DCAT 3/SSN-SOSA/Schema.org/SPARQL）与 16 个行业本体（制造 IOF+AAS、能源 IEC CIM、金融 FIBO、医疗 SNOMED CT+FHIR+OBO、建筑 IFC+ifcOWL、数字孪生 DTDL/WoT、智慧城市 SAREF 全系列…）；关键提示：ISO 正式标准多需付费，但 **OWL/RDF 开源实现通常 GitHub 免费可得** `#Ontology #顶层本体 #行业本体 #语义层 #开源标准 #OWL #RDF #参考资料`
- [EvoOntology：让 Data Agent 自己维护本体层（自进化 Ontology）](topics/evontology-self-evolving-ontology.md) — 「DataFunTalk」对人大 RUC-DataLab 论文《EvoOntology》（arXiv 2609.15779，2026-09-14 开源）的解读：把 Ontology 从「提前写好的静态说明书」改成「Agent 运行时查询 + 用执行轨迹反向更新的服务」。**静态 Semantic Layer 塞进 Prompt 反而降准**（DDR-Bench Trajectory-Wise：Sonnet-5 72.5%→57.5%→EvoOntology 81.3%；GPT-5.6-sol 68.5%→65.5%→93.5%）；三层结构 Content（Terms/Mappings/Constraints/Evidence）/Schema/Tool，按需经 MCP browse·resolve 查询；Builder Agent 冷启动 → Evolution Agent 分析轨迹定位该改哪层 → 生成**局部 Patch** → Candidate vs Parent 成对评测 Gate 才接受（取消 Gate 89.5%→78.3%）；**成本反降**（总 Token 52.6K→42K，轮数 14.6→8.4，−20%）；跨模型不通用（Jaccard ≤0.62，迁移至少降 6.6pt）；层贡献 Tool 57%/Content 34%/Schema 9% →「怎么用」比「补多少」更重要；⚠️ 媒体解读稿，数字未见第三方验证 `#Ontology #本体论 #语义层 #Data Agent #自进化 #MCP #EvoOntology #轨迹归因 #企业AI`
- [Pi Agent 的 Context 管理：组装、增长、压缩与重建](topics/pi-agent-context-management.md) — 「大模型智能」转载「青稞AI」（cecilia，2026-09-28，约 1.4 万字）：以 earendil-works 开源终端编码 Agent **Pi** 为对象拆解 Context 管理全景。**Context 五要素**（System Prompt / Tool Definitions / User Messages / Assistant Messages / Tool Results），**Model·Harness·Environment 三分工**；**KV-Cache 友好三原则**（保持前缀稳定、动态信息向后追加、用标准消息结构）；**Runtime/Session/Services 分层**（切 Session 必须同步重建 cwd 决定的配置/Skill/扩展，避免环境错配）；**Skill 两阶段加载**（System Prompt 只放 name/description/location 索引 → 匹配后 read 正文）；**agent_end 只终结本轮 Run 而非 Context**，历史沉淀到 Session State；**工具输出预算三步**（预算内全量 / 超预算截断预览 / 完整落盘按需 read，2000 行·50KB 双限）；**两层 Failover**（Provider 重发不改 Context / Session 先回滚失败消息再重建）；**Compaction 九个细节**（切点不能落在 Tool Result、split-turn 补因果、previous-summary 增量合并、summary 自带预算、生成 task continuation state 而非聊天总结、read/write/edit 文件清单程序化保留、摘要不走 Agent Loop、重建为 CompactionSummary 消息类型、压缩记录持久化可追踪）；结论「RunLoop 管增长，Compaction 管降维与重建」`#Pi Agent #上下文工程 #Context #compaction #KV-Cache #Agent-Harness`
- [AgentConnect](entities/agentconnect.md) — 开源可自托管的 Agent 托管平台（Apache 2.0，2026-08）：把 Anthropic「Claude Tag」的 **@Agent 下发任务**模式产品化——IM（Discord/Slack/Telegram/GitHub/GitLab）里 @ 角色 → 后台异步执行 → 结果回传；**多角色托管**（每角色独立模型/记忆/工作区/权限/MCP/Connectors/Skill/沙箱）+ **Harness 可换**（Claude Code / Codex / DeepSeek Harness 一键创建）；触发源含 Webhook / 代码仓库事件 / 定时 Schedule；实操演示跨境电商选品链路（百炼 MCP 取数 → 飞书多维表格落表 → 气泡图分析 → 文档回传 Discord）；可信数据源= MCP，Skill 固定分析步骤与校验规则，输出保留数据时间与来源；与 OpenClaw 同问题空间（区别：多角色+可换 Harness vs 单 Agent+分层记忆）`#工具 #开源 #AI Agent #Agent托管平台 #MCP #自托管`
- [Datastrato 2.0：Agent Context 的三重支柱（统一元数据 → 开放语义层 → Ontology）](topics/datastrato-agent-context-three-pillars.md) — 「DataFun」DACon 2026 预告 + Datastrato 2.0（Gravitino 2.0 企业版）发布稿（2026-09-16）：Agent 从"回答问题"走向"推理/决策/执行"后，瓶颈从模型能力前移到**企业上下文**；三重支柱逐层递进——统一元数据（Apache Gravitino 跨云跨引擎）→ 开放语义层（钉死"一个指标多个口径"）→ Ontology（把业务意图映射到操作边界内）；建法纠偏：自上而下易生上下文孤岛、自下而上推不出业务含义，**混合路径**（场景牵引建模 + 元数据连接 + 反馈迭代）最可持续，因为**上下文会过期、不保鲜会把 Agent 带偏**；⚠️ 来源为厂商自述 + 活动宣传 `#Agent上下文 #元数据 #语义层 #Ontology #Gravitino #AI-Context-Platform`
- [Apache Ossie 实战：给 AI 取数系统搭一层业务语义地基](topics/apache-ossie-ai-data-retrieval.md) — 「胡二说八道」续篇（2026-08-22）：难的不是让模型写 SQL，而是让它知道数据是什么意思；三层业务语义知识库（Ossie 结构化语义 + Wiki 解释/例外 + 图/向量库关系与反向映射）；八步取数链路（理解→召回语义→召回业务知识→关系扩展→生成 SQL→执行→代码二次处理→可视化可追溯）；四类验证（SQL 逻辑/强业务规则/数据量级/历史问句对比）；语义层持续更新闭环（元数据同步 + 历史问句沉淀 + 测试集）`#Ossie #语义层 #AI取数 #Text-to-SQL #指标治理`
- [紫东太初 ZDTaichu5.0‑9B：10B 内空间具身最强通用多模态模型](topics/zdt-taichu-5-0-9b.md) — 中科紫东太初 2026-09-15 开源约 9B 参数通用多模态模型：支持单/多图、长视频、任意分辨率；九大空间理解基准自称 8 项组别第一，四层能力链（空间感知→三维推理→具身条件推理→物理交互决策）；自适应循环推理（熵门控 + 前向传播内部循环 + 阻尼/双停判据/状态回滚）；稀缺点是**除权重外开放整套空间多模态数据生产管线**（预训/SFT/退火/GRPO 全环节）；⚠️ 全部成绩为厂商自述（2026-09）`#紫东太初 #多模态大模型 #空间具身 #具身智能 #开源`
- [MetaRSI-v1：把 RSI 拆成 Data / Model / Harness 三个可组合算子](topics/metarsi-v1-recursive-self-improvement.md) — CosmosMind + 清华/北大/斯坦福：把递归自我改进（RSI）拆成 Data-RSI / Harness-RSI / Model-RSI 三算子，共享同一 RSI Kernel（Observe→Diagnose→Propose→Validate→Execute→Select→Export，仅 Diagnose/Propose 由模型做）+ 禁止改评估器的权限边界；H→M 非法（旧数据过期）；三级递归（算子→RSI²→MetaRSI²）；Qwen3.5-35B-A3B 四项平均 +10.9 pt（其中 3.6 pt 来自动态调度）；Harness-RSI 已开源为 RSI-Harness（2026-09）`#RSI #递归自我改进 #Harness #Agent-Harness #自改进Agent`
- [任务 DAG 多 Agent 编排：Anthropic 费马大定理项目的启示](topics/agent-task-dag-orchestration.md) — Anthropic 用几十个 Claude Agent 在 Lean 4 中协作（11 天 / 约 1300 万行 Lean / 30,300 中间定理）完成费马大定理端到端机器验证；核心不是"如何启动多 Agent"，而是把任务状态从对话记忆外置到定理依赖图（DAG）——节点存"要交付的结果"而非角色、proof-sketch 让"方案成立 ≠ 工作完成"、按里程碑调度、验证器独立于 Agent 报告（2026-09）`#多Agent #Agent编排 #任务DAG #Anthropic #Lean4`
- [时空可组合性编程范式 — Cordis 与动态组合演算](topics/spatiotemporal-composability.md) — 北大+DeepSeek-AI 论文分析（arXiv 2608.25512，92 页）：把 effect/coeffect 从编译期下沉为运行时机制（revertible effects 逆变换 LIFO 回滚 + reactive coeffects 规格驱动激活/停用 + 统一 context 范式），Cordis 元框架经 Koishi 4000+ 插件生产验证，直指自演化 Agent Harness 的热可组合性；附知乎社区解读对照（granularity mismatch / episode 嵌套 / Confluence 反 state drift）（2026-08）`#编程语言理论 #Effect-Systems #动态组合 #Agent-Harness #Cordis #DeepSeek`
- [LoopArena：把模型的 Loop 调度能力单独拎出来考](topics/looparena-benchmark.md) — 阿里 DreamX 开源评测：固定 Worker（Qwen3.7-Plus）只考 Controller，GPT-5.5 全面第一（Type III 也仅 24.69%），Type II 成本降 64% 且排序一致（ρ=0.97），Type I 全套最低 0.31 美元（2026-08）`#LoopArena #Loop Engineering #Agent评测 #Controller #基准测试`
- [用户画像系列文章 · 参考资料汇编](sources/user-profile-series-reference.md) — 九主题完整参考资料清单（基础/提高/应用篇），每节含核心知识点/写作大纲/参考资料链接 `#用户画像 #标签体系 #参考资料`
- [本体建模五步法：本体论+AI如何进入复杂工业场景](topics/ontology-modeling-five-steps.md) — 企业架构EA之家：业务梳理→本体建模→数智化融合→智能体构建→智能体运行，实体五类/属性四类/关系六类/跨域影响网络，规则+生成式双驱动可信决策（2026-08）`#本体论 #Ontology #多智能体 #企业AI #语义层`
- [LLM-as-a-Verifier：验证作为新的 Scaling 轴](topics/llm-as-a-verifier.md) — 推理时把 LLM 当验证器（Best-of-N 选优）：logprob 期望连续评分+多标准分解+pivot 排序，deepseek-v4-flash 自验证 Terminal-Bench 2.1 达 88% Pass@1，超 Claude Fable 5 且成本 11 倍便宜（2026-07）`#LLM-as-a-Verifier #推理时验证 #Best-of-N #DeepSeek #自验证`
- [各大模型厂商 KV-Cache 处理方式全景对比](topics/kv-cache-providers-comparison.md) — 六厂商 KV Cache 机制/定价对比：DeepSeek 磁盘缓存+MLA 压缩 64 token 最细粒度、Claude 显式断点、GPT-5 自动、Gemini/Qwen 混合，含按场景选型与 Prompt 优化实践（2026-06）`#KV Cache #Prompt Caching #推理优化 #DeepSeek #MLA`
- [用户画像系列：从标签体系到 AI 检索](topics/user-profile-series.md) — 用户画像九主题资料汇编（标签体系/应用场景/挖掘/存储/人群圈选/ID-Mapping/AI检索/营销/推荐），含写作大纲与合规提醒（2026-08）`#用户画像 #标签 #Bitmap #ID-Mapping #RAG`
- [Anthropic 数据分析 Agent：Claude 自动化 95% 内部数据分析](topics/anthropic-data-analytics-agent.md) — Anthropic 官方实践：分层数据技术栈（数据基础/可信数据源/Skill）+ 三级验证体系，无 Skill 准确率 21%→有 Skill 95%+（2026-06）`#Anthropic #Claude #数据分析 #Agent #语义层`
- [Milvus 3.0 Highlight：词法+语义高亮解决 Agent 搜索噪音](topics/milvus-3-0-highlight.md) — Milvus 3.0 高亮能力：BM25/TextMatch 词法高亮 + 自研语义高亮模型（与 Context Pruning 一体两面，可剪 80% 上下文），降低 RAG/Agent 检索噪音与 token 成本（2026-08）`#Milvus #向量数据库 #RAG #上下文剪枝`
- [J-Space 插件让 DeepSeek V4 Pro 0813 全面超越 Fable 5](topics/j-space-deepseek-v4-pro-0813.md) — 推理时控制协议插件 J-Space Cognition Suite V3.6 缩小"能力实现损失"，让 V4 Pro 0813 在多数 Agent/Coding 基准上超越 Fable 5（2026-08）`#DeepSeek #AI Agent #推理时控制 #基准测试`
- [从 Arrow 到 Iceberg 到 Polaris 到 Ossie：语义标准化的最后一块拼图](topics/data-stack-semantic-standardization.md) — 大数据栈十年五层开放标准演进：Parquet 文件层→Arrow 内存层→Iceberg 表格式→Polaris 目录层→Ossie 语义层（2026），AI Agent 倒逼语义标准化 `#agent #大数据 #语义`
- [WorkBuddy 数仓专家团：AI 智能体驱动的数仓全流程自动化](topics/workbuddy-data-warehouse-expert-team.md) — 58 五角色 AI 专家团（指标库定规则 + 详细设计文档中枢 + 全自动开发），人工只维护指标库 `#WorkBuddy #AI Agent #数仓 #自动化`
- [万象文档归档索引](topics/wanxiang-docs-archive.md) — 万象美事文档空间完整归档概述与导航 `#万象 #文档归档 #导航`
- [万象文档完整目录树](topics/wanxiang-docs-tree.md) — 823 个文档的完整目录树，点击可跳转到本地 Markdown 文件 `#万象 #目录树 #本地文档`
- [万象标签处理与 CK 入库流水线](topics/wanxiang-tag-ck-pipeline.md) — 基于美事文档爬取的标签→CK 6步处理流水线完整梳理，含格式化、位图构建、并发控制、查询模式 `#万象 #ClickHouse #数据接入`
- [AI 网关与模型路由：聚合多模型免费额度](sources/ai-gateway-model-routing.md)
- [LLM Wiki](sources/karpathy-llm-wiki-methodology.md)
- [MCP 模型上下文协议 — 官方文档解读](sources/mcp-official-intro.md)
- [PYTHIA：本地无密钥 AI Agent，全球实时感知 + 预测](sources/pythia-local-ai-agent.md)
- [RAG 作为 Agent 组件](sources/rag-as-agent-component.md)
- [RAG 评估与 DeepEval 方案](sources/rag-evaluation-deepeval.md)
- [UZI-Skill：AI 股票深度分析插件](sources/uzi-skill-stock-analysis.md)

### Entities
- [HyperFrames](entities/hyperframes.md) — HeyGen 开源的程序化视频渲染框架（Apache 2.0）：把做视频变成写网页（HTML + `data-*` 排时间线 → 无头浏览器逐帧渲染 → FFmpeg 编码 MP4），帧级精确、输出可复现；内置 20 个 Agent Skills 让 AI 编程助手全流程出片，配套 50+ 组件市场 / Studio / Figma 导入 / 云端渲染；是 [[html-video]] 的默认渲染引擎（2026-08）`#视频生成 #开源工具 #html-to-video #Agent Skills #HeyGen #HyperFrames`
- [紫东太初](entities/zdt-taichu.md) — 中科院自动化所孵化的跨模态"国家队"，全球首个中文千亿参数级多模态大模型，SAIL 奖 + 网信办备案 + 信通院可信认证"双认证"；2026-09 开源 ZDTaichu5.0‑9B `#公司 #多模态大模型 #中科院自动化所 #具身智能`
- [Apache Burr](entities/apache-burr.md)
- [AutoLink](entities/autolink.md)
- [BMAD](entities/bmad.md)
- [CC-Connect](entities/cc-connect.md)
- [cc-switch](entities/cc-switch.md)
- [Claude Code](entities/claude-code.md)
- [Codex CLI](entities/codex-cli.md)
- [Comet](entities/comet.md)
- [ECC (Everything Claude Code)](entities/ecc.md)
- [Firecrawl](entities/firecrawl.md)
- [FlashRT](entities/flashrt.md)
- [FuseAI](entities/fuseai.md)
- [GitHub Spec Kit](entities/spec-kit.md)
- [GSD (Get Shit Done)](entities/gsd.md)
- [gstack](entities/gstack.md)
- [Hermes Agent](entities/hermes-agent.md)
- [html-video](entities/html-video.md)
- [Huashu Design](entities/huashu-design.md)
- [InfiFusion](entities/infifusion.md)
- [khazix-skills](entities/khazix-skills.md)
- [LightRAG](entities/lightrag.md)
- [MemPalace](entities/mempalace.md)
- [Milvus](entities/milvus.md) — Zilliz 开源向量数据库，3.0 新增 Highlight 词法/语义高亮 + Context Pruning 上下文剪枝（可剪 80%），面向 RAG/Agent 检索降噪 `#向量数据库 #RAG #上下文剪枝`
- [mergekit](entities/mergekit.md)
- [MUX0](entities/mux0.md)
- [OpenClaw](entities/openclaw.md)
- [OpenSpec](entities/openspec.md)
- [OpenSquilla](entities/opensquilla.md)
- [PageAgent](entities/pageagent.md)
- [PYTHIA（本地 AI Agent 实时感知工具）](entities/pythia.md)
- [RAG-Anything](entities/rag-anything.md)
- [SeedER](entities/seeder.md)
- [Snail AI](entities/snail-ai.md)
- [Superpowers](entities/superpowers.md)
- [Understand Anything](entities/understand-anything.md)
- [Unsloth](entities/unsloth.md)
- [UZI-Skill（游资技能库）](entities/uzi-skill.md)
- [Llama-3](entities/llama-3.md)
- [Mistral](entities/mistral.md)
- [DeepSeek](entities/deepseek.md)
- [J-Space Cognition Suite](entities/j-space-cognition-suite.md) — 推理时控制协议插件：不修改权重，通过工作空间/路由/持久账本/checkpoint 等闭环减少"能力实现损失"，V3.6 助 V4 Pro 0813 超越 Fable 5 `#AI Agent #推理时控制 #开源`
- [Qwen](entities/qwen.md)
- [RoaringBitmap](entities/roaringbitmap.md) — 高效压缩位图数据结构，大数据人群圈选标准库，官方仓库 github.com/roaringbitmap/roaringbitmap `#Bitmap #数据结构 #万象`
- [万象](entities/wanxiang.md) — 58集团一站式增长服务平台，标签画像/人群圈选/用户编码，823文档归档入口 `#万象 #数据资产 #增长平台`

### Concepts
- [用户-标签 Bitmap 构建：工程实现详解](concepts/bitmap-construction-engineering.md) — 基于 wanxiang-data-jobs 源码的完整工程级分析，含 Spark UDAF、RoaringBitmap 序列化、Base64 编码、CK 写入、Bucket 分桶全流程 `#Bitmap #工程实现 #Spark #RoaringBitmap`
- [用户-标签 Bitmap 位图构建](concepts/user-tag-bitmap-construction.md) — 用 RoaringBitmap 压缩位图表示"用户-标签值"集合关系，user_code 直接作为 bit 位置索引，支持 O(1) 级集合交并差运算 `#Bitmap #标签 #万象 #ClickHouse`
- [2026年上半年绩效自评](topics/h1-2026-performance-review.md)
- [IDMapping — 58 用户 ID 关系映射体系](topics/idmapping.md) — 58 同城多业务线用户 ID 体系（imei/wimei/wuser/58-id）间建立映射的服务，实时 IDMapping V1.0 面向万象实时营销与圈选场景 `#IDMapping #用户ID #58同城`
- [万象 ID 映射 — 实现方案与实现流程](topics/wanxiang-idmapping-design.md) — 代码级实现设计文档：生产侧 Flink（IdMappingTransferV1，24 并行/5s 窗口/batch=100）转设备 ID 为手机号写延迟 WMB；消费侧圈选（ExpressionSelectProcessFunction）双链路 ID 转化与离线补全；服务端 norman-oneservice-idmapping（SCF RPC queryIDMapping）；采集→入库→服务→消费→回流修复全链路闭环 `#IDMapping #万象 #Flink #Redis`
- [58 集团统一指标系统 — API 网关方案设计](topics/58-indicator-api-gateway-design.md)
- [星火灰度上线方案 — 云平台环境隔离与灰度路由](topics/xinghuo-grayscale-deployment.md)
- [Agentic RAG：RAG 从独立系统到 Agent 组件](topics/agentic-rag.md)
- [Agent工具选择问题](concepts/agent-tool-selection.md)
- [Agent记忆系统](concepts/agent-memory-system.md)
- [AI Agent 技术全景报告 2026](topics/ai-agent-landscape-2026.md)
- [AI Agent（智能体）](concepts/ai-agent.md)
- [AI Native 研发体系](topics/ai-native-dev-system.md)
- [AI 编程（AI Programming / AI Coding）](concepts/ai-programming.md)
- [AI 网关与模型路由](concepts/ai-gateway.md)
- [FDE (Forward Deployed Engineer)](concepts/fde.md)
- [Firecrawl — AI 原生的网页数据采集引擎](topics/firecrawl-web-scraping.md)
- [Karpathy AI编码方法论](topics/karpathy-ai-coding-methodology.md)
- [LLM Wiki — 基于 LLM 的结构化知识库方法论](topics/llm-wiki-methodology.md)
- [Loop Engineering](concepts/loop-engineering.md)
- [MCP 模型上下文协议（Model Context Protocol）](concepts/mcp-model-context-protocol.md)
- [OKF 开放知识格式](concepts/okf-open-knowledge-format.md)
- [OpenSquilla — AI 代码生成的自验证与自修复](topics/opensquilla-ai-self-verification.md)
- [OpenAI 内部数据代理（Data Agent）](concepts/openai-data-agent.md)
- [Prompt Caching](concepts/prompt-caching.md)
- [RAG 检索增强生成（Retrieval-Augmented Generation）](concepts/rag-retrieval-augmented-generation.md)
- [RAG 评估体系与方法论](topics/rag-evaluation.md)
- [Snail AI — Java 生态的企业级 AI Agent 平台](topics/snail-ai-agent-platform.md)
- [Spec驱动开发 (SDD)](concepts/spec-driven-development.md)
- [Spring AI 基础上实现 MCP 与接口统一管理 — 方案深度研究报告](topics/spring-ai-mcp-architecture-research.md)
- [StarRocks Catalog 数据加速策略深度分析：同构 vs 异构](topics/starrocks-catalog-acceleration-strategy.md)
- [StarRocks 物化视图深度解析：原理、使用与场景](concepts/starrocks-materialized-view.md)
- [StarRocks 跨数据源查询方案（深度调研）](topics/starrocks-cross-data-source-query.md)
- [Unsloth — 消费级 GPU 高效微调大模型](topics/unsloth-efficient-llm-finetuning.md)
- [万象AI分析平台](topics/wanxiang-ai-analysis.md)
- [上下文工程 (Context Engineering)](concepts/context-engineering.md)
- [群体智能（Swarm Intelligence / 蜂巢理论）](concepts/swarm-intelligence.md) — 去中心化自组织涌现智能，与多 Agent 系统、人工蜂群效应的深度联系 `#AI #群体智能 #多Agent #分布式系统`
- [本体论 (Ontology)](concepts/ontology.md)
- [模型微调（Fine-tuning）](concepts/model-finetuning.md)
- [模型融合（Model Fusion / Model Merging）](concepts/model-fusion.md)
- [测试驱动开发（Test-Driven Development, TDD）](concepts/test-driven-development.md)
- [混合专家模型（Mixture of Experts, MoE）](concepts/moe-mixture-of-experts.md)
- [红绿回归测试（Red-Green-Regression Pipeline）](concepts/red-green-regression-testing.md)
- [统一开发范式 (OpenSpec × Superpowers)](concepts/dev-flow-unified-paradigm.md)
- [自改进AI Agent](concepts/self-improving-agent.md)
- [已 Push 代码撤回：Git revert vs reset](concepts/git-revert-vs-reset.md) — 公共分支用 revert，私有分支用 reset，面试高频题 `#Git #版本控制 #工作流`

### Syntheses
- [Cordis 与既有组合方案逐项对比](synthesis/cordis-vs-existing-composability-approaches.md) — 把 Cordis 的时空可组合性与 React useEffect / Spring DI / Erlang 热升级 / DSU 逐项对比（粒度/逆操作责任/撤销顺序/依赖响应式/生命周期次序/热替换/失败回滚），结论：仅 Cordis 同时覆盖时间+空间两轴 `#deepseek #harness`
- [用户画像：概念与方法论（两篇资料综合）](synthesis/user-profile-concept-methodology.md) — Persona vs User Profile 辨析、标签五维分类、结构化/半结构化/非结构化标签体系、四层建模（TF-IDF/分类聚类/回归SVM/预测）、标签权重公式（衰减×行为×TF-IDF）、构建七步流程与三大误区（2026-08）`#用户画像 #Persona #UserProfile #标签体系 #方法论`
- [语义高亮技术全景：从词法匹配到语义剪枝](synthesis/semantic-highlighting-techniques.md) — 2026 语义高亮技术综述：Encoder-only token 打分→句子级聚合流程、Zilliz/Provence 代表模型、H&S 防注入模式，token 成本降 70-80% `#语义高亮 #RAG #上下文剪枝 #综述`
- [ES 倒排索引 Bitmap 机制研究与万象借鉴方案](synthesis/elasticsearch-bitmap-inverted-index-adoption.md) — Lucene 倒排索引位图机制源码级研究（FOR/PFOR/IndexedDISI/filter cache）+ ES vs CK 对比 + 实时圈选/嵌套圈选/画像分析三场景借鉴方案 `#Elasticsearch #倒排索引 #Bitmap #万象`
- [万象人群包提取方案](synthesis/wanxiang-crowd-package-extraction.md) — CK 原生位图存储替代宽表的人群包圈选/导出/限制/分包方案，ES→CK 位图架构演进 `#万象 #RoaringBitmap #ClickHouse #人群包`
- [2026上半年万象项目复盘](synthesis/2026-h1-wanxiang-review.md)
- [AI增强开发三件套：把Vibe Coding拉回工程交付](synthesis/ai-dev-trifecta.md)
- [AI编程Agent框架对比分析](synthesis/agent-framework-comparison.md)
- [BMAD vs OpenSpec：AI驱动开发的航母与特种兵](synthesis/bmad-vs-openspec.md)
- [LLM 模型融合深度报告：原理、路线、实现与评测](synthesis/model-fusion-deep-report.md)
- [Agent Memory 五篇关键论文综述](synthesis/agent-memory-five-papers.md)
- [OpenClaw vs Hermes Agent — 执行派 vs 进化派全面对比](synthesis/openclaw-vs-hermes.md) — 龙虾 vs 爱马仕，2026 年两大顶流 AI Agent 框架对比 `#OpenClaw #Hermes #龙虾 #爱马仕`

### Reports
- [Claim Health](reports/claim-health.md)
- [Contradictions](reports/contradictions.md)
- [Lint Report](reports/lint.md)
- [Low Confidence](reports/low-confidence.md)
- [Open Questions](reports/open-questions.md)
- [Person Agent Directory](reports/person-agent-directory.md)
- [Privacy Review](reports/privacy-review.md)
- [Provenance Coverage](reports/provenance-coverage.md)
- [Relationship Graph](reports/relationship-graph.md)
- [Stale Pages](reports/stale-pages.md)
<!-- openclaw:wiki:index:end -->


## 手工摄入补充

### 主题

- [AI 画风图鉴：Hailey 第一辑 13 种风格](topics/hailey-ai-art-styles-first-collection.md) — 13 类画风、13 张原样图与封面，保留原样例和作者提示词入口，附读图分析与替代题材示例。 `#AI生图 #ai-art-style #ai-video #image-generation`
- [12 个设计 Skill：从设计系统到视觉验收](topics/ui-design-twelve-skills.md) — 12 项推荐的项目定位、API 快照与适用边界，区分规则文档和完整工具链，未做安装实测。 `#design-skills #ui-ux #agent-skills`

### 概念

- [AI 画风选择与一致性控制](concepts/ai-art-style-consistency.md) — 以轮廓、色彩、材质、空间和时间维度验收连续镜头的视觉规则。 `#AI生图 #ai-art-style #visual-consistency`
