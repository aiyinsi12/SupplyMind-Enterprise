面向制造业供应链场景开发的多租户、只读 Agent 数据分析平台，围绕“数据接入—知识入库—受控分析—结果校验—报告交付—监控审计”构建完整业务闭环。

项目地址:
推荐阅读顺序：先了解项目背景与业务闭环，再查看技术架构和模块流程；需要动手时进入快速启动与实验路线，准备求职时再查看简历模板和面试题。
项目介绍
1. 项目简介与简历写法
SupplyMind 企业级供应链 AI 平台
AI Agent / RAG 应用开发｜全栈开发
项目简介：面向制造业供应链分析场景开发的多租户、只读 Agent 数据分析平台。系统安全接入 PostgreSQL/MySQL 业务数据库与企业知识库，通过持久化 LangGraph 多 Agent 运行时完成问题路由、并行数据分析、Advanced RAG、受控 SQL、事实校验和报告生成，并结合 RBAC、长期记忆、MCP/A2A、人工审批、事务 Outbox、SSE 断线续传、评测门禁与可观测性，保证分析过程安全、可追溯、可恢复。
技术栈：React 18、TypeScript 5.6、Vite 6、FastAPI、SQLAlchemy、Alembic、PostgreSQL、pgvector、MySQL、Redis、Celery、LangChain 1.x、LangGraph 1.x、OpenAI-compatible API、MCP、A2A、LiteLLM、MinIO/S3、Docker Compose、Helm、OpenTelemetry、Phoenix、Prometheus、Grafana、GitHub Actions
负责功能：
1. 多 Agent 分析链路：基于 LangGraph 构建显式状态图，使用结构化 Router、Handoff、Send 并行 Subagent、事实校验、人工审批和 PostgreSQL Checkpointer，实现数据、知识与混合分析路径。
2. Advanced RAG：实现父子分块、Multi-Query、HyDE、Dense、PostgreSQL BM25、RRF、Rerank、父文档上下文和来源定位，并记录每个检索阶段的耗时、候选数与降级原因。
3. 只读数据分析与 SQL Guard：接入 PostgreSQL/MySQL 数据源，完成凭据加密、主机限制、Schema 同步、表白名单、只读 SQL 校验、行数与超时控制，避免模型直接执行任意 SQL。
4. MCP 与 A2A：独立部署 MCP Server，提供 Schema、SQL、知识检索、图表和报告工具；使用短期租户令牌、RBAC、Schema 校验、审计和审批控制工具调用，并提供只读 A2A Agent Card、任务与流式接口。
5. 状态、记忆与可靠性：将分析运行、事件、检查点和长期记忆分层持久化，引入事务 Outbox、Celery、心跳、取消、重试和 Last-Event-ID，支持浏览器断线和 Worker 故障后的恢复。
6. 报告与 AI 治理：生成带引用的 Markdown/PDF 报告，使用 MinIO/S3 存储并在下载时重新鉴权；建立数据集、模型版本、EvaluationRun 和安全自进化候选流程，通过评测与人工采纳控制上线。
7. 工程交付与可观测性：接入 Compose、Helm、CI、安全扫描、SBOM、Prometheus、Grafana、OTLP 和 Phoenix，统一观察 API、Agent、Subagent、RAG、模型、任务和工具调用。
2. 业务背景
制造企业的生产、库存、采购、质量和销售数据通常分散在 ERP、MES、WMS、SRM 等不同系统中。分析人员既要理解业务口径，又要跨库取数、编写 SQL、核对指标和整理报告，响应速度慢，过程难复用，结论也很难追溯到具体数据与文档。
SupplyMind 将只读业务数据、企业知识口径与 Agent 分析统一到同一平台。业务人员可以用自然语言提出“近 30 天各工厂生产达成率与缺料风险”之类的问题，系统在组织权限和数据白名单内完成数据查询与知识检索，返回可验证的行数据、图表、引用和报告，而不是只输出一段无法复核的模型文字。
3. 项目核心功能大纲
角色
主要模块
核心动作
组织管理员
成员、数据源、知识库、审批、审计
配置只读连接、同步 Schema、维护白名单、管理成员与高风险操作
分析师
分析会话、Agent 轨迹、图表、报告
发起数据/知识/混合分析，查看 SQL、引用、事件和报告
只读成员
运营总览、分析结果、报告
查看授权结果，不创建分析或修改资源
平台管理员
组织治理、系统状态、评测与运行观测
管理平台级组织与依赖状态，仍遵循最小权限和审计
系统服务
API、Worker、Beat、MCP、Agent、RAG、对象存储
执行受控分析、异步任务、事件续传、报告交付和指标采集
4. 技术栈选型
层级
技术
前端与交互
React 18、TypeScript 5.6、Vite 6、React Router、Radix UI、ECharts、Playwright
后端与数据
FastAPI、SQLAlchemy、Alembic、PostgreSQL、pgvector、MySQL
Agent 与 RAG
LangChain 1.x、LangGraph 1.x、Multi-Query、HyDE、Dense、BM25、RRF、Rerank
模型与协议
OpenAI-compatible Chat/Embedding/Rerank、LiteLLM Gateway、MCP、A2A
异步与存储
Redis、Celery、MinIO/S3、事务 Outbox
工程与观测
Docker Compose、Helm、GitHub Actions、OpenTelemetry、Phoenix、Prometheus、Grafana
5. 项目架构图
暂时无法在飞书文档外展示此内容
6. 项目模块划分与业务流程
1. 用户在组织空间中选择数据源、知识库并提出供应链问题。
2. API 创建会话、AnalysisRun 和 OutboxEvent，提交后由 Worker 接管。
3. 执行器恢复会话与长期记忆，Router 选择 data、knowledge、hybrid 或 unsupported。
4. Data Subagent 通过 MCP 获取 Schema、规划 SQL、经过 SQL Guard 并执行只读查询；Knowledge Subagent 运行 Advanced RAG。
5. Synthesis Agent 基于行数据、引用和允许的记忆生成答案，Verifier 检查证据；高风险工具进入人工审批。
6. 事件通过 SSE 实时推送，断线后按 Last-Event-ID 从 PostgreSQL 回放。
7. 完成后写入会话、步骤、报告、引用与候选记忆，PDF 异步导出到 MinIO/S3。
7. 学习与使用入口
8. 本地快速启动
git clone https://github.com/lengbaiy/supplymind-enterprise-course.git
Set-Location supplymind-enterprise-course
Copy-Item .env.example .env
docker compose up -d --build
docker compose ps
Invoke-RestMethod http://localhost:8000/api/v1/health/live
Invoke-RestMethod http://localhost:8000/api/v1/health/ready
9. 使用边界与安全约束
- 外部数据源只允许只读访问；写入、DDL、多语句、危险函数和越权表必须被拒绝。
- 模型输出不能直接执行，必须经过结构化校验、工具权限和 SQL Guard。
- 跨组织资源统一返回 404；报告下载、事件恢复、记忆与审计同样校验组织归属。
- Chat、Embedding、Rerank、S3、OIDC、MCP 等密钥不能进入前端、仓库、截图或录屏。
- 本项目是原创教学实现，不是 DB-GPT fork；未完成生产压测的能力不能描述为已有生产 SLA。
10. 课程完成标准
1. 保存可复现的 run_id、checkpoint_thread_id 和 Trace ID。
2. 展示 Router、Handoff、并行 Subagent、SQL Guard、RAG、Verifier 和审批轨迹。
3. 证明 SQL、行数据、图表与 RAG 引用可以回到真实来源。
4. 演示 SSE 断线续传、Worker/模型/数据源失败和恢复路径。
5. 生成 Markdown/PDF 报告，验证对象存储记录和下载鉴权。
6. 完成组织隔离、角色权限、评测门禁、自动化测试、安全扫描与回滚说明。

---
完整课件正文：以下内容统一按“目标 → 设计取舍 → 项目落点 → 失败边界 → 测试验收”展开。
一、项目初始化与环境搭建
1. 本章目标与完成标准
本章的目标不是把页面打开，而是建立一套可重复启动、可定位故障、可继续开发的课程基线。完成后，应能说清楚 API、Worker、MCP Server、PostgreSQL、Redis、MinIO、前端和可观测组件之间的关系，并用健康检查和最小调用证明依赖链真实可用。
1.1 可观察的检查点
1. Docker Compose 配置解析通过，核心服务进入 running 或 healthy。
2. /api/v1/health/live 证明进程存活，/api/v1/health/ready 证明数据库、Redis、对象存储等关键依赖就绪。
3. 前端、API 文档、MinIO、Prometheus、Grafana 与 MCP Server 可以访问。
4. Alembic 迁移处于单一 head，Worker 能消费任务，Beat 能触发周期任务。
5. Chat、Embedding、Rerank 分别完成最小连通性验证；未配置时必须明确失败并返回 Trace ID，不能用模拟结论冒充成功。
2. 技术选型与职责边界
2.1 为什么使用 FastAPI 作为服务入口
选择 FastAPI 不只是因为异步性能，而是项目同时包含普通 CRUD、长时间 Agent 运行、SSE、文件上传、健康检查和协议路由。依赖注入可以统一传递 Principal、AsyncSession 与租户上下文，Pydantic 则让 HTTP Schema 与模型结构化输出采用一致的校验方式。
2.2 为什么使用 PostgreSQL 同时保存业务状态、检查点与向量
组织资源、分析事件、AgentStep、报告和长期记忆都需要事务一致性；知识 chunk 又需要 pgvector。放在同一数据库中，可以在租户过滤和文档版本约束下完成向量回查，也能让运行终态、事件序号和 Outbox 在同一事务中提交。规模继续增长时可以拆分，但当前实现优先保证一致性和可运维性。
2.3 Redis 与 Celery 的分工
Redis 承担 Broker、结果后端和短期通知，Celery Worker 执行分析、摄取、评测和 PDF 导出，Beat 扫描 Outbox 与超时任务。业务终态仍写 PostgreSQL，不能用 Redis 队列长度代替运行状态。
2.4 模型、MCP 与 A2A 为什么分层
OpenAI-compatible Client 负责模型能力，MCP 负责受控工具调用，A2A 负责外部 Agent 发现和任务协议。三者解决的问题不同：模型不能直接获得数据库权限，外部 Agent 也不能绕过 SupplyMind 的组织、审批和事件体系。
技术
项目职责
为什么这样划分
FastAPI
REST API、认证依赖、SSE、健康检查
请求入口保持轻量，长任务交给 Worker
PostgreSQL + pgvector
组织、会话、运行事件、报告、检查点、记忆与向量
业务事实、Agent 状态与检索证据统一持久化
Redis + Celery
Broker、结果后端、事件通知、摄取与导出任务
异步执行与业务状态分离，Redis 不作为最终事实来源
LangGraph
Router、Handoff、并行 Subagent、校验、审批与恢复
把流程控制显式化，避免由一次模型调用决定全链路
MCP Server
Schema、只读 SQL、知识检索、图表和报告导出工具
工具能力独立部署，并统一执行 RBAC、参数校验与审计
React + TypeScript
组织、数据源、知识库、分析会话、Agent 控制台和报告
只负责交互与状态呈现，不持有数据库或模型密钥
3. 项目目录与模块边界
supplymind-enterprise-course/
├─ backend/      FastAPI、Agent、RAG、MCP、Celery、Alembic、测试
├─ frontend/     React 控制台、Hermes Shell、API/SSE 客户端、E2E
├─ database/     演示数据、数据契约与种子说明
├─ infra/        LiteLLM、OTel、Phoenix、Prometheus、Grafana、Helm
├─ docs/         配置、架构、API、交付、验收与回滚
└─ scripts/      环境重置、评测门禁、验收与 Helm 冒烟
backend/app/core 提供配置、安全和横切能力，app/modules 按领域组织服务与仓储，app/agents 负责状态图和执行器，app/rag 负责检索与排序，app/mcp_runtime 负责工具协议。这个边界让业务服务、Agent 编排和基础设施可以分别测试。
4. 环境准备与启动顺序
建议准备 Docker Desktop、Git、Node.js 22、Python 3.12 和 PowerShell。首次启动先复制环境变量，再构建基础服务：
Copy-Item .env.example .env
docker compose config --quiet
docker compose up -d --build
docker compose ps
Invoke-RestMethod http://localhost:8000/api/v1/health/live
Invoke-RestMethod http://localhost:8000/api/v1/health/ready
基础环境已经包含 API、Worker、Beat、MCP Server、PostgreSQL、Redis、MinIO、演示数据源和前端。需要统一模型网关时启用 enterprise-ai profile；需要 OTLP、Phoenix、Prometheus 和 Grafana 时启用 observability profile。两个 profile 可以同时开启。
5. 密钥与模型配置
JWT、凭据加密、MCP 服务密钥、Chat、Embedding、Rerank、S3 和 OIDC 配置只能进入本地 .env、部署 Secret 或企业密钥系统。项目允许在不配置模型时运行登录、权限、数据源、报告列表和大屏，但真实分析与 RAG 必须失败得清楚，不能静默回退成静态答案。
6. 常见故障的定位顺序
1. 先用 docker compose ps 判断是容器未启动还是应用未就绪。
2. 再看 API、Worker、MCP Server 的最近日志，保留 Trace ID 和任务 ID。
3. 数据库问题检查迁移、连接串和租户上下文；模型问题分别检查 Chat、Embedding、Rerank 端点。
4. SSE 中断先确认运行事件是否已持久化，再检查 Redis 通知与客户端重连。
5. 只有明确的开发环境才能重置数据卷，生产回滚不能用删卷代替。
7. 本章验收
docker compose exec -T api pytest -q tests/test_api_smoke.py tests/test_llm_configuration.py
docker compose exec -T api ruff check app scripts tests
npm --prefix frontend test
npm --prefix frontend run build
二、核心状态设计、组织隔离与持久化
1. 为什么 Agent 必须有显式状态
SupplyMind 的一次分析会跨越身份校验、资源选择、路由、并行工具调用、答案生成、事实校验、人工审批和报告落库。如果只把这些信息藏在 Prompt 或前端状态里，失败后无法恢复，也无法解释“谁在什么组织里，用了哪些证据得出结论”。因此项目把状态分成请求上下文、运行状态、持久化检查点和长期记忆四层。
2. SupplyMindState 状态设计
2.1 输入状态
输入状态包含 tenant_id、user_id、role、run_id、conversation_id、问题以及数据源、知识库标识。组织和角色进入状态后，后续每个节点和工具调用都能继承同一安全上下文。
2.2 中间状态
route、selected_subagents、subagent_results、citations、trace、errors、attempts 和 token_usage 描述运行过程。列表字段使用 Annotated reducer 合并，并行 Subagent 返回结果时不会相互覆盖。
2.3 输出与控制状态
answer 保存结构化答案，verified、verification_error 和 retry_target 控制校验与回退，requires_approval、approval 和 completed 控制人工审批与终态。
3. 组织上下文与角色权限
认证只回答“用户是谁”，多租户访问还必须回答“当前代表哪个组织、具有什么角色、可以操作哪些资源”。数据源、知识库、会话、分析、事件、报告、记忆和审计都带 tenant_id。跨组织资源统一返回 404，避免利用 403/404 差异探测资源是否存在。
角色矩阵分为 viewer、analyst、org_admin 和 platform_admin。权限不仅影响前端导航，也会进入 API 依赖、服务层查询、MCP 工具白名单和审批流程；前端隐藏按钮不是安全边界。
4. PostgreSQL Checkpointer 与会话恢复
4.1 Checkpointer 生命周期
RuntimeContainer.start() 根据数据库类型创建 PostgreSQL Saver 或内存 Saver，并在图编译前完成 setup；执行结束后按生命周期释放资源。生产环境的恢复能力来自持久化 Saver，内存实现只适合测试和本地降级。
4.2 thread_id 与幂等
checkpoint_thread_id 由 tenant_id、user_id 和 conversation_id 组成。同一次会话恢复时复用该标识，新分析则创建新的 run_id。节点恢复仍要重新校验当前成员关系和资源归属，不能把旧检查点当作永久授权。
生产运行时使用 PostgreSQL Checkpointer，开发或测试可以使用内存实现。每次分析按“组织：用户：会话”生成 checkpoint_thread_id，LangGraph 编译时注入 checkpointer 和 store。节点失败、等待审批或进程重启后，可以从持久化状态继续，而不必重新执行已经完成的工具调用。
5. 长期记忆与检查点的边界
检查点保存一次会话如何运行，长期记忆保存用户可复用的偏好和业务上下文，两者不能混用。长期记忆只允许 communication、kpi_interest、factory_scope、product_line、time_range 和 role_context 等白名单类别，并校验置信度、长度、敏感信息、版本与过期时间。用户可以关闭、查看或删除自己的记忆。
6. 事件、Outbox 与事实来源
分析运行、AgentStep、AnalysisEvent、报告与审批记录保存在 PostgreSQL；Redis 用于任务和通知，不是最终事实来源。事务 Outbox 先把领域变化和待发布事件一起提交，再由后台分发，避免“数据库已完成但消息丢失”或“消息已发出但事务回滚”。
6.1 测试与验收
docker compose exec -T api pytest -q tests/test_organization.py tests/test_memory_policy.py tests/test_outbox_dispatch.py
6.2 完成检查
- 管理员、分析师、只读成员和平台管理员的页面权限与接口权限一致。
- 第二组织不能读取第一组织的数据源、知识库、会话、事件、报告、记忆和审计详情。
- Agent 中断后能使用同一 checkpoint_thread_id 恢复，不重复执行已完成工具。
- 长期记忆只保存白名单类别，敏感内容、低置信度和过期内容不会进入上下文。
- Outbox 在 Broker 故障后可以重新分发，数据库终态保持一致。
三、多 Agent 主流程与 LangGraph 编排
1. Agent 在项目中的职责
Agent 负责理解问题、选择分析路径、调度受控工具和组织答案，但不负责绕过权限、直接执行任意 SQL 或凭空补足证据。确定性的安全规则仍由身份依赖、MCP 工具、SQL Guard 和服务层完成。这样的分工让模型负责“推理”，代码负责“约束”。
2. 为什么使用 LangGraph
一次供应链分析既可能只查业务数据，也可能只查知识库，还可能并行执行两条路径后再合并。LangGraph 用显式节点、条件边、Send、Handoff、检查点和中断表达这些控制关系，比把所有逻辑塞进一个 Prompt 更容易恢复、测试和审计。
3. 主流程节点
节点
输入
输出
失败策略
load_context
租户、用户、会话
成员关系与长期记忆
成员无效则终止
router
问题与资源
route、置信度、Subagents
模型失败降级 hybrid
subagent
路由后的子任务
行数据、图表或引用
记录工具错误与降级
synthesize
证据与记忆
结构化答案、流式 token
流式失败回退 direct_answer
verify
答案、行数据、引用
通过、重试或审批
证据不足回到 synthesize
暂时无法在飞书文档外展示此内容
3.1 load_context
加载会话、组织成员关系和长期记忆，并生成可恢复的 thread_id。读取不到有效成员关系时直接失败，不能进入后续分析。
3.2 router 与并行 Subagent
Router 输出 data、knowledge、hybrid 或 unsupported，并附带置信度。模型路由失败时降级到 hybrid，同时记录 degraded 事件。hybrid 路径通过 Send 并行运行数据分析与知识研究，结果由 reducer 合并。
3.3 synthesize、verify 与 approval
Synthesis Agent 只基于查询行、引用和允许的记忆生成结构化答案，并把流式 token 写入运行事件。Verifier 检查是否存在直接回答和可验证证据；失败时回到 synthesize，涉及高风险工具时进入 approval_gate，通过后才完成。
4. 数据分析 Subagent
数据路径先通过 MCP 获取 Schema，再让模型生成 SQL 计划。SQL 在本地和 MCP Server 两侧都要经过只读校验；失败后最多带错误原因修复一次。执行成功后返回标准化行数据和图表规格，执行失败则保留阶段、尝试次数和原因。
5. 知识研究 Subagent
知识路径调用 knowledge.search，返回 Advanced RAG 的各阶段轨迹、引用、分数和降级告警。Synthesis 只消费这些结构化证据，不把检索文本当作可执行指令。
6. 成功、失败与恢复
成功后持久化路由、SQL、行数据、洞察、图表、引用、AgentStep、会话消息和报告，并按记忆策略提取候选记忆。失败后写入错误类型和根因；等待审批时状态变为 waiting_approval，检查点保留继续执行所需的上下文。
7. 测试与演示检查点
docker compose exec -T api pytest -q tests/test_enterprise_agent_graph.py tests/test_agent_graph.py tests/test_mcp_protocol.py
1. 分别演示 data、knowledge、hybrid 与 unsupported 路由。
2. 证明 hybrid 两个 Subagent 并行运行，最终答案仍只有一个合并出口。
3. 模拟 SQL 被拒绝、Rerank 失败、模型流式失败和审批中断，检查事件与恢复路径。
四、只读数据源与 SQL Guard
1. 业务目标
供应链分析的价值来自真实业务数据，但模型生成 SQL 天生具有不确定性。项目的目标不是让模型“尽量写对”，而是让任何 SQL 在进入数据库前都经过确定性校验，并把数据源范围、表白名单、行数、超时和审计固化为不可绕过的执行边界。
2. 数据源生命周期
组织管理员创建 PostgreSQL 或 MySQL 数据源，凭据加密保存；系统校验允许主机、测试连接、同步 Schema，再选择可访问表。分析时使用短连接和只读账号，不把客户数据库挂载到应用容器，也不把密码返回前端。
3. Schema 先于 SQL
Data Subagent 先调用 schema.lookup 获取当前租户、当前数据源和当前白名单下的表结构，再把最小必要 Schema 交给模型规划 SQL。这样既减少 Prompt 噪声，也避免模型引用不存在或未授权的表和字段。
4. SQL Guard 的确定性边界
4.1 语句与语法边界
validate_read_only_sql 只接受单条 SELECT 或 WITH，拒绝写操作、多语句、危险函数和注释绕过。Guard 在 Worker 规划后执行一次，MCP Server 执行前再执行一次，避免协议边界之间出现策略漂移。
4.2 表白名单与行数预算
允许表来自当前数据源同步后的 Schema，不由模型自由声明。默认 sql_max_rows=500，超出预算的查询要被改写或拒绝；只读账号和查询超时作为数据库侧的第二层保护。
4.3 审计与错误回传
拒绝结果包含可定位但不泄露凭据的原因，并与租户、用户、run_id、tool 和 Trace ID 关联。Planner 可以使用该原因修复一次，最终失败会进入 AnalysisEvent，而不是被包装成空数据。
校验层
规则
目的
语句结构
只允许单条 SELECT 或 WITH
拒绝写操作、DDL 与多语句拼接
危险能力
拒绝危险函数、注释绕过和不受控表达式
降低外带、锁表和资源消耗风险
资源范围
表必须位于当前数据源白名单
阻止跨表、跨组织与系统库访问
执行预算
限制最大行数与查询超时
避免全表扫描拖垮业务库
审计
记录租户、用户、工具、SQL、结果与 Trace
支持复盘与责任追踪
5. 为什么不能只依赖 Prompt
“请只生成安全 SQL”只是模型指令，不是安全机制。提示词可能被用户问题、检索文本或模型漂移影响，而 SQL Guard、MCP RBAC 和只读数据库账号属于不同层的确定性控制。只有三层同时存在，才能把一次模型错误限制为可观察的拒绝事件。
6. 修复、失败与返回
SQL 计划失败后，执行器把 Guard 或工具错误作为结构化原因返回给 Planner，最多重试一次。第二次仍失败就终止数据路径，不伪造空结果。成功后对 Decimal、日期、字节和历史编码问题做安全归一化，再生成图表规格并进入答案合成。
7. 测试与验收
docker compose exec -T api pytest -q tests/test_sql_guard.py tests/test_datasource_security.py
验收至少覆盖 SELECT、CTE、越权表、写操作、多语句、危险函数、超时、超量返回以及第二组织访问第一组织数据源。
五、知识库 RAG 与 Advanced RAG
1. 业务目标与边界
结构化数据回答“发生了什么”，企业知识库解释“指标口径是什么、流程为什么这样规定”。SupplyMind 的知识库不是把整篇文档塞给模型，而是把文档版本、父子分块、检索分数和来源位置一起管理，使每条结论都能回到原文证据。
2. 文档入库与版本化
系统接收 Markdown、TXT 和 PDF，完成文本抽取、内容哈希、文档版本、父子分块与 Embedding。新版本处理完成后再切换为可检索状态，旧版本保留审计信息，避免半成品索引进入线上查询。
3. 为什么需要父子分块
小 chunk 更容易精确召回，但单独阅读可能缺少标题、表头和相邻定义；大 chunk 上下文完整，却容易稀释关键词。项目用子 chunk 参与 Dense/BM25 检索，再映射回父文档上下文，在准确率和可读性之间取得平衡。
4. Advanced RAG 检索链路
当前默认配置为：Multi-Query 3 路，Dense Top K 30、BM25 Top K 30、融合 Top K 20、Rerank Top K 8、RRF 常数 60。这些值不是固定答案，而是课程基线；调整前应先用固定评测集比较 Recall、Precision、P95 和模型调用成本。
暂时无法在飞书文档外展示此内容
4.1 查询规划
Multi-Query 从不同角度改写问题，HyDE 生成假设性答案用于补充语义表达。规划失败时保留原始问题继续检索，并记录降级原因。
4.2 Dense、BM25 与 RRF
Dense 解决词面不同但语义接近的问题，PostgreSQL BM25 负责技术名词、指标名和字段名的精确命中。RRF 按排名融合多路结果，不要求不同检索器的分数处于同一量纲。
4.3 Rerank 与父上下文
融合后的候选进入 Rerank，失败时按融合排名降级。最终结果回查父文档、版本、chunk 和来源位置，Synthesis Agent 只使用这些证据生成答案。
5. Prompt 注入与安全
知识文档属于不可信输入。检索文本只能作为证据，不能修改系统指令、扩大工具权限或要求执行代码。MCP 工具仍按租户和角色校验，RAG 命中不会自动获得新的数据访问能力。
6. 质量评估
评估不只看“回答像不像”，还要分别观察召回率、精确率、答案相关性、证据覆盖、引用正确性、延迟和成本。通过固定评测集比较 Dense、Dense+BM25、RRF、Rerank 与父上下文的增益，并用 CI 门禁阻止质量明显回退。
7. 测试与故障演练
docker compose exec -T api pytest -q tests/test_knowledge.py tests/test_retrieval.py tests/test_advanced_rag.py tests/test_evaluation_gate.py
1. 模拟 Embedding、BM25、Rerank 分别失败，验证降级轨迹。
2. 检查引用能定位到知识库、文档版本、子 chunk 与父上下文。
3. 注入带指令的恶意文档，证明它不能改变工具权限或 SQL 边界。
六、AI 服务、MCP 工具与结构化输出
1. AIService 的统一能力边界
backend/app/services/llm.py 中的 OpenAICompatibleClient 是模型能力入口，统一处理 Chat、Embedding、Rerank、流式文本和结构化 JSON。业务代码不直接拼接供应商 SDK，从而可以在同一接口下切换直连模型或 LiteLLM Gateway，并统一超时、错误和观测口径。
2. Prompt 输入治理
Router、Data、Knowledge、Synthesis 和 Verification 使用不同的系统目标。DynamicAgentMiddleware 根据当前步骤、角色和允许的记忆生成动态上下文，同时把可调用工具限制在角色白名单内。检索文本、用户问题和工具返回都属于不可信输入，不能覆盖系统指令。
3. 结构化输出与校验
3.1 JSON 提取
_chat_json 要求模型返回 JSON，并把解析失败统一转换为模型响应错误。业务方法不直接从自由文本中猜测字段，避免一次格式漂移污染后续节点。
3.2 Pydantic Schema 校验
AnswerPlan、路由结果、SQL 计划、检索优化和记忆候选都通过 Pydantic 约束类型、枚举和必填字段。Schema 是模型输出进入业务代码前的契约。
3.3 降级不是伪造成功
允许的降级必须有真实可用的下游，例如 Router 失败转 hybrid、Rerank 失败保留 RRF、流式失败使用已经校验的 direct_answer。没有真实结果时应失败并保留 Trace，不能返回静态样例。
路由、SQL 计划、答案计划、检索优化和记忆提取都要求结构化结果。模型响应先经过 JSON 解析和 Pydantic Schema 校验，再进入业务流程；缺字段、类型错误或越界值会转成 ModelResponseError，由调用节点决定重试、降级或终止，而不是把不完整字典继续向下传递。
4. 真实模型能力
方法
职责
失败边界
route_question
输出 data、knowledge、hybrid、unsupported 与置信度
降级到 hybrid 并记录事件
plan_sql
根据最小 Schema 生成 SQL 与业务洞察计划
必须再经过 SQL Guard；最多修复一次
optimize_retrieval_query
生成 Multi-Query 与 HyDE 输入
失败时保留原始查询
rerank
对融合候选重新排序
失败时保留 RRF 顺序
answer_question / stream_text
生成结构化答案并流式输出
流式失败时回退结构化 direct_answer
extract_memories
提取可复用的用户偏好候选
仍需 MemoryPolicy 白名单与敏感信息校验
5. 为什么把工具放到 MCP Server
Schema 查询、SQL 执行、知识检索、图表生成和报告导出通过独立 MCP Server 暴露。Worker 使用 Streamable HTTP 或受控 stdio Client 调用，每次工具请求携带 90 秒短期租户令牌；Server 再校验租户、角色、参数 Schema 和工具权限，并写入审计。这样即使 Agent Prompt 出错，也不能绕过工具层安全规则。
6. 五个核心工具
1. schema.lookup：读取当前数据源允许的表与字段。
2. sql.query：执行经过 Guard 的只读 SQL。
3. knowledge.search：运行 Advanced RAG 并返回引用与阶段轨迹。
4. chart.render：把行数据转换为受控图表规格。
5. report.export：创建报告导出请求；高风险操作进入人工审批。
7. MCP、A2A 与边界
MCP 解决“Agent 如何安全调用工具”，A2A 解决“其他 Agent 如何发现并调用 SupplyMind”。项目提供只读 Agent Card、JSON-RPC 任务创建/查询/取消和 SSE 流式结果。A2A 仍复用组织身份、分析运行和事件体系，不建立第二套绕过权限的执行通道。
8. 测试与验收
docker compose exec -T api pytest -q tests/test_llm_configuration.py tests/test_mcp_registry.py tests/test_mcp_protocol.py tests/test_runtime_safety.py
七、长期记忆、异步任务、报告与 AI 治理
1. 长期记忆如何进入分析闭环
分析开始时按“租户/用户”读取允许的长期记忆，例如关注的 KPI、工厂范围、产品线、时间范围和沟通偏好；答案完成后再提取候选记忆。记忆不是自动永久保存：它必须通过类别白名单、置信度、长度、敏感信息和过期策略，用户也可以关闭、查看或删除。
2. 为什么长任务必须异步
2.1 适合异步化的任务
文档解析与向量化、Schema 同步、Agent 分析、评测和 PDF 导出都可以重试、耗时较长，适合进入 Celery。登录、权限判断、资源列表和下载鉴权仍应留在请求链路。
2.2 API、Outbox 与 Worker 的交接
API 先提交业务记录和 Outbox，再触发队列投递；Worker 按业务 ID 读取最新状态后执行。Broker 短暂不可用只影响投递速度，不会让已经提交的分析请求消失。
文档摄取、Schema 同步、Agent 分析、评测和 PDF 导出都可能超过普通 HTTP 请求时长。API 先创建业务记录和 Outbox 事件，再由 Celery Worker 执行；Beat 负责扫描未分发 Outbox、超时任务和需要恢复的工作。这样浏览器断开不会让任务状态消失。
3. 任务幂等、重试与 Watchdog
任务以业务 ID 作为幂等边界，Worker 执行前重新读取数据库终态，避免重复消费造成二次写入。Watchdog 只重试满足条件的中间状态，不会把 cancelled、waiting_approval 或明确的业务拒绝重新提交。超过次数后进入可观察的失败/死信状态。
4. 报告生命周期
Agent 完成后生成 Markdown 报告和引用清单；PDF 作为异步导出任务生成，嵌入中文字体并把标准 Markdown 表格渲染为原生表格。文件进入 MinIO/S3，下载时重新校验组织和报告归属。历史导出不会被静默覆盖，需要新渲染规则时创建新的导出版本。
5. 人工审批
只读查询和知识检索可以自动执行，报告导出等被标记为需要审批的工具会让图在 approval_gate 中断。审批记录保存请求者、工具、参数摘要、决策和时间；批准后从检查点继续，拒绝后以明确状态结束。
6. 评测与安全自进化
项目把运行信号、训练样本、数据集版本、模型版本和 EvaluationRun 分开建模。评测计算检索精确率/召回率、答案相关性和词汇证据一致性，并通过 scripts.evaluation_gate 进入 CI。Hermes 的“自进化”只生成提示词、检索、工具、策略或记忆的改进候选；候选必须经过评测、安全门禁和人工采纳，不能在线自行修改生产策略。
7. 失败演练
1. 停止 Broker，确认 Outbox 记录仍存在，Broker 恢复后可以重新分发。
2. 终止 Worker，确认运行状态不会被误标为 completed。
3. 让 PDF 导出失败，检查任务、错误、对象记录和重试次数。
4. 构造低质量评测结果，证明 CI 质量门禁失败。
8. 测试与验收
docker compose exec -T api pytest -q tests/test_memory_policy.py tests/test_task_watchdog.py tests/test_outbox_dispatch.py tests/test_reports.py tests/test_evaluation_gate.py
docker compose exec -T api python -m scripts.evaluation_gate
八、FastAPI API、SSE 与可观测性
1. FastAPI 应用边界
backend/app/main.py 负责应用生命周期、CORS、Trace、Prometheus、健康检查和路由挂载；backend/app/api.py 维护兼容的 /api/v1 契约，新的领域能力逐步下沉到 app/modules。API 创建资源和任务，Worker 执行长流程，MCP Server 执行受控工具。
2. API 领域划分
领域
核心资源
关键约束
身份与组织
登录、刷新、OIDC、成员、角色、组织切换
令牌哈希、state/nonce、跨组织 404
数据与知识
数据源、Schema、知识库、文档与版本
凭据加密、白名单、摄取状态、引用
分析与 Agent
会话、运行、事件、步骤、审批、取消与重试
幂等、检查点、终态持久化
报告与评测
Markdown、PDF 导出、数据集、模型版本、EvaluationRun
异步任务、对象鉴权、质量门禁
系统与协议
live/ready/metrics、MCP、A2A、审计
服务令牌、Trace、协议级租户隔离
3. SSE 事件协议
3.1 事件结构
事件使用数据库 sequence 作为 SSE id，事件名描述阶段，data 只放结构化载荷。token 事件改善等待体验，completed 才代表终态已经落库，客户端不能把连接关闭误判为成功。
3.2 服务端回放循环
stream_events 先查询 sequence 大于游标的持久化事件，发送后更新游标；没有新事件时等待通知，并每 15 秒发送 heartbeat。终态且游标追平后才结束响应。
3.3 客户端解析
services/sse.ts 维护文本 buffer，按空行切分事件；AnalysisRoute.tsx 更新 lastEventId 并在重连请求头中携带。事件投影与数据库详情共同构成刷新后的恢复界面。
每个 AnalysisEvent 拥有单调递增的 sequence，服务端编码为 id、event 和 JSON data。事件包括 route_selected、subagent_started、retrieval_stage、tool_result、token、degraded、approval_required、completed、failed 和 cancelled。客户端按块解析，并用相同事件驱动步骤时间线与最终结果。
4. 断线续传与 Last-Event-ID
前端重新连接 /analyses/{run_id}/stream 时携带最近的 Last-Event-ID。服务端先回放 PostgreSQL 中更大的 sequence，再等待新事件；终态且游标追平后关闭连接，空闲期间发送 heartbeat。刷新页面不需要重新执行 Agent。
5. Outbox 与一致性
API 创建运行时，在同一事务中写入 AnalysisRun 和 OutboxEvent。提交后尝试投递 Celery；即使 Broker 临时不可用，Beat 也可以根据未分发 Outbox 重试。这个模式解决了数据库事务与消息发送之间的“双写”问题。
6. Trace、Metrics 与 GenAI Span
请求没有 X-Trace-Id 时生成 UUID，并在响应、审计、任务和错误中持续传递。Prometheus 记录 HTTP、Agent、Subagent、RAG 阶段、模型 token 和失败降级指标；OpenTelemetry 记录 Agent、工具和 RAG Span。启用 observability profile 后，OTel Collector 将 Trace 送入 Phoenix，Prometheus 与 Grafana 提供运行指标。
7. 验收
Invoke-RestMethod http://localhost:8000/api/v1/health/live
Invoke-RestMethod http://localhost:8000/api/v1/health/ready
Invoke-RestMethod http://localhost:8000/api/v1/metrics
docker compose exec -T api pytest -q tests/test_api_smoke.py tests/test_metrics.py tests/test_outbox_dispatch.py
九、React 企业控制台、Hermes 与供应链大屏
1. 前端技术栈与职责
前端使用 React 18、TypeScript 5.6、Vite 6、React Router、Radix UI、Lucide React 和 ECharts。它负责组织上下文、受控导航、分析会话、Agent 轨迹、数据表格、图表和错误状态，不保存数据库、模型或对象存储密钥。
2. Hermes 外层框架
frontend/src/app/hermes.tsx 在根组件提供 Hermes 上下文，声明会话编排、安全自进化和人审工具三类能力。Hermes 不是另一个后端 Agent，而是把工作区 Shell、分析会话和 Agent 控制台统一到同一交互边界，使用户能看到当前阶段、证据、审批和失败状态。
3. 信息架构与权限导航
路由按功能懒加载，覆盖运营总览、项目管理、企业管理、大屏配置、分析会话、Agent 平台、数据源、知识库、报告、组织审计和系统状态。route-registry.ts 把导航能力映射到后端返回的角色权限；页面组件还会使用 AccessGuard，但真正的授权仍由 API 完成。
4. API 客户端与令牌轮换
frontend/src/services/api.ts 统一附加 Bearer Token、解析错误和 Trace ID。并发请求遇到 401 时复用同一个刷新 Promise，避免多个页面同时重放 refresh token。失败响应通过 TraceIdNotice 保留可用于后端排查的标识。
5. 分析会话与 SSE 恢复
5.1 事件到 UI 状态的映射
analysis-stream.ts 将 router、memory、rag、subagent、schema、sql_planner、sql_guard、query、insight、approval 和 report 映射为稳定阶段。新增后端事件时应先更新协议类型，再更新前端投影，避免未知事件被静默当成成功。
5.2 重连与最终结果
重连只补事件，不重新创建 AnalysisRun。收到 completed 后，前端再用运行详情中的结构化结果渲染表格、图表、引用和报告入口；token 文本不能替代最终结果。
AnalysisRoute.tsx 保存最后一个事件 ID，重连时设置 Last-Event-ID；services/sse.ts 负责流式分块和事件解析，analysis-stream.ts 将 Router、记忆、RAG、Subagent、SQL Guard、审批和报告事件映射为可读阶段。用户看到的是持久化运行的实时投影，而不是前端自造进度。
6. 供应链大屏的数据链路
大屏筛选时间、工厂和产品线后，由后端选择当前租户的 active 数据源，校验六张业务表白名单，再执行生产、库存、质量、采购和销售聚合。结果生成指标卡、趋势与排行，缓存优先 Redis、其次数据库快照；缺表或查询失败时返回 DataSourceError，不用前端随机数填充。
7. 页面状态与质量门禁
所有数据页面都要覆盖 loading、empty、error、forbidden 和 success，移动端导航、登录深链、角色受限页面和长文本也要可用。单元测试使用 Vitest/Testing Library/MSW，浏览器主路径使用 Playwright。
npm --prefix frontend test
npm --prefix frontend run build
$env:PLAYWRIGHT_BASE_URL="http://localhost:5173"
npm --prefix frontend run test:e2e
十、Docker Compose、Helm、CI 与回滚
1. Compose 服务与 Profiles
基础 Compose 启动 postgres、redis、demo-postgres、demo-mysql、retail-postgres、minio、api、worker、beat、mcp-server 和 frontend。enterprise-ai profile 增加 LiteLLM Gateway；observability profile 增加 OTel Collector、Phoenix、Prometheus 与 Grafana。生产环境应把数据库、Redis、S3、OIDC 和密钥替换为受管服务。
2. 发布前的迁移与配置检查
发布前先验证 Compose/Helm 配置，再执行 Alembic。API、Worker 和 MCP Server 必须使用兼容的代码与 Schema；涉及事件格式、检查点或报告对象格式的改动要先验证向后兼容，不能让旧运行在发布后无法恢复。
3. Helm Chart
infra/helm/supplymind 提供 API、Worker、Frontend、Ingress、ConfigMap 和 HPA 模板，生产凭据通过 existingSecret 注入。HPA 只解决无状态服务容量，Worker 队列、数据库连接、模型限额和对象存储仍需要单独做容量规划。
4. GitHub Actions 质量门禁
4.1 后端门禁
后端 Job 在 Python 3.12 上执行 pytest、evaluation_gate、Ruff、compileall 和 Alembic 单一 head 检查。功能测试通过但评测质量下降，同样不能合并。
4.2 前端与浏览器门禁
前端先执行 Vitest 和生产构建，E2E 再启动真实 Compose 依赖、迁移数据库、等待 ready，并用 Playwright 验证主路径；失败时归档 Compose 日志。
4.3 交付与安全门禁
Helm/Compose 检查配置可渲染，安全 Job 执行 Gitleaks、pip-audit、npm audit、Trivy 文件与镜像扫描，并生成 CycloneDX SBOM。
Job
真实检查
backend
pytest、evaluation_gate、Ruff、compileall、Alembic 单一 head
frontend
npm ci、Vitest、TypeScript/Vite build
frontend-e2e
Compose、迁移、API ready、Playwright、失败日志归档
helm / compose
helm lint/template、开发与 trial 配置解析
security
Gitleaks、pip-audit、npm audit、Trivy 文件与镜像扫描、CycloneDX SBOM
5. 发布验证
docker compose config --quiet
docker compose exec -T api alembic upgrade head
docker compose exec -T api pytest -q
docker compose exec -T api python -m scripts.evaluation_gate
docker compose exec -T api ruff check app scripts tests
npm --prefix frontend test
npm --prefix frontend run build
powershell -ExecutionPolicy Bypass -File scripts/helm-smoke.ps1
powershell -ExecutionPolicy Bypass -File scripts/acceptance-report.ps1 -RunTests
6. 回滚顺序
1. 停止会写入新字段、新事件或新对象格式的应用版本。
2. 确认 PostgreSQL 备份、MinIO/S3 对象、Redis 队列和当前 Alembic revision。
3. 优先回滚 API、Worker、Beat、MCP Server、Frontend 镜像及 Helm values。
4. 验证旧版本能读取现有检查点、AnalysisEvent、Outbox 和报告对象。
5. 只有 downgrade 已证明可逆且数据兼容时，才执行 Alembic 降级。
6. 重新验证 live/ready、组织隔离、Agent 恢复、SQL Guard、RAG、审批、报告和 Trace。
禁止用删除 PostgreSQL、Redis、MinIO 或 Phoenix 数据卷代替生产回滚。带 -WithVolumes 的重置脚本只能用于明确确认后的本地演示环境。
7. 最终课程验收
1. 使用四种角色和第二组织验证权限矩阵与跨组织隔离。
2. 连接 PostgreSQL/MySQL 数据源，完成 Schema 同步、白名单和 SQL 拒绝路径。
3. 上传知识文档，展示 Advanced RAG 各阶段、引用位置和降级轨迹。
4. 运行一次 hybrid 分析，保存 run_id、checkpoint_thread_id、事件、SQL、行数据、引用、图表和报告。
5. 模拟 Broker、Worker、Embedding、Rerank、MCP 或数据源失败，证明状态与 Trace 可定位。
6. 完成后端、评测、前端、E2E、Helm、Compose、安全扫描、SBOM 和回滚说明。
8. 代码依据
主题
仓库路径
Agent 与状态
backend/app/agents/
RAG 与记忆
backend/app/rag/、backend/app/memory/
MCP 与 A2A
backend/app/mcp_server.py、mcp_runtime/、api.py
事件、任务与报告
services/events.py、agents/executor.py、services/reports.py
前端
frontend/src/app/、features/、services/
部署与 CI
docker-compose.yml、infra/、.github/workflows/ci.yml
本课件按仓库最新提交 ea665843ce89c1c6d2192a69586c0b13b07af522（2026-08-25）校准。后续代码变化应同步更新“已实现能力、失败边界、验收命令和代码依据”。
十一、项目面经（基于学员真实面试经历改编）
1. 介绍一下这个项目，完整链路是怎样的？
参考回答：
这个项目是一个面向制造业供应链分析的 AI 数据分析平台。用户可以直接用自然语言提问，比如“最近三个月哪些物料库存积压比较明显”“华东地区交付延期的主要原因是什么”。
系统不会直接把问题交给大模型回答，而是会先判断问题类型。如果是查业务数据，就走 SQL 分析；如果是问制度、流程、产品说明，就走知识库 RAG；如果既要查数据又要结合制度给建议，就走混合分析。
完整链路大概是：
用户提问 → 鉴权和租户识别 → Router 路由 → 并行执行 SQL / RAG 子任务 → 事实校验 → 人工审批（需要时）→ 生成带引用报告 → SSE 流式返回
其中 SQL 只能读取，不能修改生产数据；报告中的数据结论和知识结论都尽量保留来源，方便后续追溯。

---
2. 为什么要做多 Agent？一个 Agent 不够吗？
参考回答：
一开始我也考虑过单 Agent，但后来发现单 Agent 很容易把很多职责混在一起。
比如用户问“库存为什么增加，应该怎么处理”，这里至少包含三件事：查库存数据、理解供应链规则、生成建议。如果全部交给一个 Agent，它既要选工具、写 SQL、检索知识库、判断数据是否可信、再写报告，Prompt 会非常长，也很难定位错误。
所以我把它拆开了：
- Router Agent：判断问题走哪条链路；
- SQL Agent：负责把问题转成受控 SQL 并获取数据；
- RAG Agent：负责从知识库找制度、流程和历史案例；
- Fact Checker：检查报告中的关键数字和引用是否一致；
- Report Agent：把前面结果整理成用户能读懂的报告。
这样做不是为了“堆多 Agent”，而是为了把职责拆清楚。后面某个环节有问题，比如 SQL 查错了，我能单独定位和优化，不会影响整个流程。

---
3. Router 是怎么判断该走 SQL、RAG 还是混合链路的？
参考回答：
Router 不只是看用户一句话，而是结合用户问题、当前租户有哪些数据源、用户权限、历史上下文一起判断。
比如用户问“本月缺货率是多少”，这是明显的数据问题，优先走 SQL；如果问“采购审批流程是什么”，它更适合走知识库；如果问“最近缺货率为什么升高，并给出改进建议”，那就需要一边查数据，一边检索制度或历史处理方案，所以会走混合链路。
Router 的输出我会要求是结构化结果，不是让模型自由输出一段话。比如会返回 sql、rag、hybrid、clarify 这几个枚举值，以及判断原因和置信度。
如果 Router 不确定，或者用户问题缺少时间范围、组织范围等关键信息，系统会优先追问用户，而不是直接猜一个范围去查数据。

---
4. LangGraph 在项目里具体怎么用？
参考回答：
LangGraph 主要是用来编排整个分析过程，不是只把它当成一个聊天框架。
我会把一次分析过程拆成多个节点，比如路由、拉取 Schema、生成 SQL、执行 SQL、知识库检索、事实校验、审批、报告生成。节点之间通过统一的 State 传递数据。
State 里会保存这次运行的核心信息，比如：
- 用户问题和租户信息；
- 当前路由结果；
- SQL、执行结果和数据来源；
- RAG 的检索结果和引用；
- 子任务执行状态；
- 当前报告草稿；
- 错误信息和运行轨迹。
有些任务可以并行，比如查数据库和检索知识库，我会用 Send 并发执行。等两个结果回来后，再进入事实校验和报告节点。
这样做的好处是，流程更清楚，节点可单独重试，也方便持久化恢复。

---
5. 为什么要做 Checkpointer？和普通数据库记录有什么区别？
参考回答：
普通数据库记录更像是业务结果，例如“这次用户问了什么、最终报告是什么、任务是否完成”。
Checkpointer 保存的是 Agent 在运行过程中的状态快照。比如刚完成 SQL 查询，但 RAG 还没结束；或者已经生成了报告草稿，正在等待人工审批。这个时候服务重启或者 Worker 挂掉，如果没有 Checkpoint，任务可能要从头跑。
有了 Checkpointer 后，系统可以从最近一次成功状态继续执行，而不是重新调用模型、重新执行 SQL。
对这种长链路任务来说，这个能力挺重要的，因为一次分析可能涉及多个模型调用、数据库查询和异步任务，全部重跑成本比较高，也可能导致结果不一致。

---
6. 你如何保证模型不会执行危险 SQL？
参考回答：
这个问题我不会只靠 Prompt 限制，因为 Prompt 本身不可靠。
我的做法是把模型生成 SQL 后，先进入 SQL Guard。SQL Guard 会做几层限制：
第一，数据库连接本身使用只读账号，即使 SQL 校验漏掉了写操作，数据库层也没有写权限。
第二，SQL 只允许单条 SELECT 或只读的 WITH 查询，像 INSERT、UPDATE、DELETE、DROP、ALTER、多语句、注释绕过等都会直接拒绝。
第三，会检查表白名单、字段范围和租户范围。模型不能随便访问所有表，也不能跨租户查数据。
第四，会加超时、最大返回行数和执行成本限制，避免出现全表扫描或者一次查几百万行。
所以这里是“模型生成建议 SQL，系统决定它能不能执行”，模型没有直接操作数据库的权限。

---
7. 如果 SQL 语法没问题，但业务口径错了怎么办？
参考回答：
这个是比 SQL 注入更实际的问题。比如模型把“已发货金额”当成“已签收金额”，SQL 能执行，但业务结论就是错的。
所以我会把 Schema 信息做得更完整一些，不只给表名和字段名，还会带字段描述、单位、时间含义、常见指标口径和关联关系。
另外，在结果出来后，Fact Checker 会做一轮校验。它不只是看 SQL 对不对，而是看最终报告中的数字、数据时间范围、SQL 结果和引用是否能对上。
对于比较重要的结论，比如“库存积压同比增长 30%”，报告里会保留对应的数据来源、SQL 摘要和统计周期。这样如果业务人员质疑，可以从结论一路回查到数据，而不是只说“模型是这么分析的”。

---
8. Advanced RAG 具体做了哪些事情？为什么不直接向量检索？
参考回答：
直接向量检索可以做基础问答，但企业知识库里经常有制度、流程、合同、产品手册这类长文档，直接切块后容易丢上下文。
所以我做的是一套组合方案：
- 文档先做父子分块：子块用于精确召回，命中后再取回父文档上下文；
- 检索时同时做 Dense 向量检索和 BM25 关键词检索；
- 两路结果用 RRF 融合；
- 对融合后的候选结果做 Rerank；
- 最后把来源、文档名、页码或段落信息带给报告。
比如用户问一个非常具体的物料编码、制度名称，BM25 往往更准确；如果用户表达比较口语化，向量检索更容易理解语义。两者结合，比只依赖其中一种稳定。

---
9. RRF 是什么？为什么不直接把向量分数和 BM25 分数相加？
参考回答：
因为这两种分数的尺度不一样。
向量检索算的是语义相似度，BM25 算的是关键词相关性，它们的数值范围和分布不一致。如果直接相加，很可能某一路分数天然更大，把另一路完全压掉。
RRF 的思路比较简单：不直接看原始分数，而是看一个结果在各自召回列表里的排名。
比如一个文档在向量检索里排第 1，在关键词检索里排第 3，那它会得到比较高的综合分；如果只在某一路出现，也能保留一定机会。
所以 RRF 更适合融合不同检索器的结果，调参也相对稳定。

---
10. 你怎么评估 RAG 效果好不好？
参考回答：
我不会只看模型最终回答“像不像对的”，而是先把检索效果单独评估。
做法是准备一批典型供应链问题，例如库存、交付、采购、供应商管理等问题，并为每个问题标注应该命中的知识文档或片段。
然后重点看几个指标：
- Recall@K：正确资料有没有被召回；
- MRR：第一个正确资料排得够不够靠前；
- NDCG：整体排序是否合理；
- Precision@K：召回的内容里有多少真正相关。
之后如果我换了 Embedding 模型、调整分块大小、修改 RRF 参数或者引入新的 Rerank，都需要跑一次评测。只有通过质量门禁，才允许上线，避免“改完感觉更智能，实际检索变差”。

---
11. MCP 在这个项目中怎么用？
参考回答：
MCP 在这里主要是把平台能力标准化成工具，让内部 Agent 或外部可信 Agent 都能以统一方式调用。
比如我会把 Schema 查询、受控 SQL 执行、知识库检索、图表生成、报告生成等能力封装成 MCP Tool。
但 MCP 不代表把工具直接裸露出去。每次调用仍然要做：
- 短期 Token 校验；
- 租户识别；
- RBAC 权限判断；
- 输入 Schema 校验；
- SQL Guard 或参数白名单；
- 调用审计；
- 必要时人工审批。
所以 MCP 解决的是“工具协议标准化”，安全和权限仍然要在工具层继续做。

---
12. MCP 和 A2A 有什么区别？
参考回答：
我理解 MCP 更偏“给 Agent 用工具”。
例如一个 Agent 要查 Schema、执行只读 SQL、查知识库，它通过 MCP 调工具就行。
A2A 更偏“Agent 和 Agent 之间协作”。比如外部的采购分析 Agent 想把一个复杂问题提交给 SupplyMind，SupplyMind 可以通过 Agent Card 声明自己有哪些能力，然后对外提供任务创建、状态查询和流式结果接口。
简单说：
- MCP：Agent 调工具；
- A2A：Agent 调另一个 Agent。
项目里两个都保留，是为了同时支持内部能力标准化和未来外部 Agent 协作，但对外开放的 A2A 能力会严格限制为只读、可审计的范围。

---
13. 为什么需要人工审批？它怎么和 Agent 流程结合？
参考回答：
不是所有分析都需要审批，但对于高风险操作，我觉得应该保留人工确认。
例如涉及敏感数据、大范围跨部门分析、成本类报表下载，或者需要对外发布的结论，系统会暂停在审批节点。
审批人可以看到这次要访问的数据源、时间范围、生成的 SQL 摘要、数据量和报告草稿。审批通过后，LangGraph 从 Checkpoint 恢复后续流程；审批拒绝后，任务结束并把拒绝原因返回给用户。
这样既保留了自动化效率，也避免模型在高风险场景里“自己做决定”。

---
14. 为什么要使用事务 Outbox？
参考回答：
它主要解决“数据库状态和异步消息不一致”的问题。
举个例子，报告生成完成后，我需要同时更新数据库状态、写审计日志、再发一个 Celery 任务去生成 PDF 或通知用户。
如果我先更新数据库，再发消息，可能数据库已经显示“报告完成”，但消息发送失败了，PDF 根本没生成。反过来先发消息也有问题，任务可能读到还没提交的数据。
所以我会在同一个数据库事务中，同时写业务数据和一条 Outbox 事件。事务提交后，由单独的任务扫描 Outbox 并可靠投递到 Celery。
即使中间重复投递，也可以通过事件 ID 和幂等处理保证不会重复生成多份结果。

---
15. SSE 断线后如何续传？
参考回答：
因为一次 Agent 分析可能比较久，所以前端通过 SSE 接收过程事件，例如“正在分析数据”“正在检索知识库”“报告生成中”。
每个事件都会有一个递增的 Event ID，并且会持久化。浏览器如果网络断开，重连时会携带 Last-Event-ID。
后端拿到这个 ID 后，就把这个 ID 之后缺失的事件补发给前端。如果任务已经结束，就补发最终状态；如果任务还在运行，就补完历史事件后继续推送新事件。
这样用户刷新页面或者网络闪断时，不需要重新提交问题，也不会丢掉分析过程。

---
16. 多租户隔离怎么做？只在表里加 tenant_id 是否足够？
参考回答：
只加一个 tenant_id 字段还不够，关键是要保证每一层都真的使用它。
登录后，JWT 会带当前租户信息。后端接口拿到 Token 后，会校验用户、租户和角色；ORM 查询会自动带租户过滤；知识库向量检索也会按租户过滤。
对象存储的路径会按租户拆分，例如不同租户的报告、文档不会放在同一个逻辑目录下。Redis 的缓存和任务 Key 也会带租户前缀，避免缓存串数据。
另外，超级管理员跨租户查看数据时，也要单独记录审计日志。核心原则是：前端隐藏不算隔离，真正的隔离必须在后端和数据层完成。

---
17. 长期记忆存什么？怎么避免记住错误信息？
参考回答：
我会把短期状态、运行状态和长期记忆分开。
短期状态是当前这次分析的上下文；运行状态是 LangGraph 的 Checkpoint；长期记忆保存的是对后续分析有价值、且相对稳定的信息，比如用户常分析的业务范围、常用指标口径、明确确认过的业务偏好。
不是所有模型输出都能写进长期记忆。比如未经事实校验的结论、敏感信息、数据库凭据、用户随口说的猜测，都不应该保存。
对于要写入的内容，我会加来源和置信度，并支持用户或管理员查看、删除和纠正。否则错误信息被长期带入后续分析，影响会越来越大。

---
18. 如果报告看起来合理，但数字是错的，你怎么排查？
参考回答：
我会从报告往下倒查，而不是先怀疑模型。
首先根据报告 ID 找到这次 Agent Run，确认它走的是 SQL、RAG 还是混合链路。
如果主要是 SQL 数据结论，我会检查：数据源、Schema 版本、生成 SQL、过滤条件、统计周期、原始结果集，以及报告里的数字是否真的来自结果集。
如果是知识结论，就看检索 Query、召回结果、RRF 排名、Rerank 结果、最终引用片段。
最后再看模型版本、Prompt 版本和 Fact Checker 的结果。
所以每个关键结论都要能追到对应的证据，而不是只保留最终一段自然语言报告。

---
19. 这个项目怎么做可观测性？
参考回答：
我把“业务运行”和“AI 链路”分开看。
Prometheus 和 Grafana 主要看系统层指标，比如接口 QPS、5xx、接口延迟、队列堆积、模型调用错误率、SQL 超时率、RAG 耗时等。
OpenTelemetry 主要做链路追踪，一条请求会带同一个 TraceId，串起 API、LangGraph 节点、子 Agent、RAG、模型调用、Celery 和 MCP 工具调用。
Phoenix 更偏 AI 侧观测，比如 Prompt、模型输出、Token、Agent 节点耗时、检索结果和评测结果。
这样出现问题时，既能看到系统有没有异常，也能看到到底是哪个 Agent 节点、哪次模型调用或哪一步检索变慢、变差或失败。