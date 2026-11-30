---
schema_version: "1.1"
metadata_schema: "1"
artifact_type: design-doc
id: DD-002
doc_type: design
layout: single
title: "DataFox Observability Control Plane"
status: review_ready
working_revision: "1"
published_revision: "0"
research_refs: []
research_not_required_reason: "Product scope and domain boundaries were reviewed against existing Agent code and upstream vmagent/Consul interfaces; this revision registers the architecture only and leaves deployment, identity and write ownership unresolved before production implementation."
adr_refs: []
design_dependencies: ["extends:DD-001"]
decision_not_required_reason: "This revision extends DD-001 without accepting a new ADR; IAM, shared-resource authorization, deployment and registration ownership remain explicit gates before corresponding production changes."
approved_by: ""
approved_at: ""
approval_ref: ""
superseded_by: ""
terminal_reason: ""
revision_reason: ""
author: "AI assistant"
owner: "Unassigned"
created: 2026-11-30
updated: 2026-11-30
---

# DataFox Observability Control Plane

This document is the entrypoint for `DD-002`. The single-file working revision owns the review boundary and extends DD-001 without replacing its published revision.

## Design Summary

统一管理应用遥测行为、采集与处理及可观测基础设施运行生命周期。采用两个业务领域、三个子系统的模块化单体：Instrumentation、Collection & Processing、Infrastructure Operations；Fleet 为授权后的查询视图，公共机制和原生集成不拥有领域决策。第一条新增业务链路是 Consul 与 vmagent 的只读核对。收益是同一业务用例保持内聚，代价是必须明确跨系统目标关联、字段写入权和 Org/Platform 授权，真实环境尚未核实。

来源：[上一版开发者架构说明书](https://github.com/XiaoWeiKIN/apm-control-plane/blob/f194839c3fdbee68582db68d1680baf48a3230d0/docs/architecture/observability-control-plane-proposal.md)，代码基线 `main@19784c2c74c9a49d8e5c5655d9db425d2cf5f432`。用户认可整体方向并授权推进登记与实施准备，未批准本次精确修订；本文件不授权生产写入、不接受 ADR-001、不解除 EP-001 BLK-002。

## Goals and Non-goals

### 1. 产品范围

Control Plane 管理可观测系统自身及监控接入的生命周期，首批对象为现有 Java Agent、vmagent、VictoriaMetrics 集群，以及用于主机和中间件监控服务发现的 Consul。后续可接入 OTel Collector、ClickHouse、vmalert 等可观测组件。

主机、MySQL、Redis 等业务资源是被观测对象；Control Plane 负责其监控接入关系，不接管它们的业务运行生命周期。

非目标：通用 CMDB、云管平台、业务中间件运维、替代 Consul SD 或 Kubernetes Operator、自建遥测数据通道、通用工作流 DSL。

核心约束：已有采集、服务发现、遥测处理和写入路径不依赖 Control Plane 在线。控制服务中断可以暂停新的管理变更，但不能中断已有数据面；该要求须通过真实故障测试验证。

#### 1.1 相对上一版的架构变化

| 上一版 | 本次建议 | 原因 |
| --- | --- | --- |
| Instrumentation、Collection & Processing、Infrastructure Operations 三个平级领域 | Telemetry Management 和 Infrastructure Management 两个业务领域；Instrumentation、Collection & Processing、Infrastructure Operations 三个子系统 | 以遥测行为与运行生命周期划分领域，而不是以 Agent 或通信协议分类 |
| Fleet 作为统一资源所有者的候选方案 | Fleet 为授权后的跨领域查询视图 | 防止重复 Inventory、身份和 Desired 状态 |
| 所有 Component 默认依附 Cluster | 根据组件真实部署形态选择身份，Cluster 非必选 | 独立 vmagent、单机 VictoriaMetrics 和 Agent 不必伪造集群 |
| 单 Org 授权连接作为初始假设 | 明确 Platform Scope 与 Org Scope；首期仍限单 Org 只读 | 避免共享基础设施被多个 Org 重复管理或越权操作 |
| 通用配置发布与任务能力 | 保留 Agent 专用发布语义，第二个真实实现出现后再提取共性 | 避免把 OpAMP Hash ACK、GitOps 和 Operator 收敛混成同一状态机 |
| readiness 探测作为首个 Fleet 切片 | readiness 是集成技术验证；MVP 必须形成 Consul 与 vmagent 的业务核对闭环 | 可达性不能证明监控接入或数据写入正常 |

## Research and Decision Inputs

### 2. 现有代码事实与演进边界

- [Agent Inventory 与数据库](../../internal/storage/gormrepo/store.go#L30-L49)：以 (org_id, instance_uid) 标识 OpAMP Agent，使用 storekit，迁移由 datafox-schema 管理。
- [发布事务](../../internal/storage/gormrepo/releases.go#L169-L210)：Java Sampling、ConfigMap 及 OpAMP Capability 专用校验；事务冻结目标、保存 Desired 和审计。
- [配置版本](../../internal/storage/gormrepo/config_revisions.go#L18-L39) 保存不可变 OpAMP ConfigMap。 [配置协调](../../internal/storage/gormrepo/reconcile.go#L27-L39) 与 [兼容性判断](../../internal/storage/gormrepo/reconcile.go#L146-L155) 同样面向 Agent 语义。
- [HTTP 路由装配](../../cmd/server/main.go#L647-L657) 保留既有 Agent/OpAMP API；[身份认证](../../internal/auth/auth.go#L11-L42) 的 Principal 当前只有 OrgID 和 CredentialID。
- [ADR-001](../adr/adr-001_agent-principal-uid-ownership.md) 为 proposed；[EP-001](../exec-plans/active/ep-001_build-control-plane/EXECPLAN.md) 仍保留 BLK-002 与未签收里程碑。既有代码和测试证据不等于生产验收。

当前实现以 Agent 管理为中心，且 OpAMP 交互、配置和数据库事务尚未完全解耦。设计不要求先搬迁代码，也不将 Agent 的发布记录泛化为基础设施操作记录。现有 Agent API、协议字节与 Hash、UID 归属、事务、CAS、回执语义和审计均保持兼容。旧 README、ARCHITECTURE 和详细合同保留其历史或现有适用范围；后续正式 Design 必须明确哪些事实需要更新，不改写批准快照。

## System Context and Invariants

控制平面负责管理决策和状态协调，原生数据平面独立运行；每种业务意图和外部可写字段只有一个合法所有者。Org 权限与平台共享资源权限分离；未确认授权、身份或实际观测完整性时，不产生猜测性的写入。现有 DD-001 的 Agent 身份、发布事务和回执语义不变。

## Proposed Architecture

### 3. 候选架构与模块职责

#### 3.1 划分标准与整体结构

业务领域（Domain）定义系统解决哪类业务问题；子系统（Subsystem）拥有完整业务用例、状态和决策；模块（Module）封装子系统内部可独立理解的职责；集成（Integration）封装外部协议与接口。公共支撑（Shared Services）提供基础机制，不拥有组件业务决策。这些是逻辑层级，不是部署单元或建包清单。

| 业务领域 | 子系统 | 核心问题 |
| --- | --- | --- |
| Telemetry Management（遥测管理） | Instrumentation（应用探针管理） | 应用如何产生遥测数据、使用什么插桩与应用侧策略？ |
| Telemetry Management | Collection & Processing（采集与处理管理） | 哪些资源应被采集、如何发现、处理及路由、是否成功接入？ |
| Infrastructure Management（可观测基础设施管理） | Infrastructure Operations（基础设施运维） | 承载遥测的组件如何部署、稳定运行、扩容及升级？ |

```mermaid
flowchart TB
    API["DataFox Admin API / Console"]
    F["Fleet / Operations: authorized read views"]
    subgraph T["Telemetry Management"]
      A["Instrumentation"]
      C["Collection & Processing"]
    end
    subgraph I["Infrastructure Management"]
      O["Infrastructure Operations"]
    end
    S["Shared: Auth / Connection / Storage / Audit / Task mechanism"]
    N["Native integrations: OpAMP / Consul / VictoriaMetrics / Kubernetes / Resource Source"]
    API --> A & C & O & F
    F --> A & C & O
    A & C & O --> S
    A & C & O --> N
```

这是候选逻辑协作图，不是 Go import 图或已部署拓扑。Admin API 将用例分派给三个子系统，Fleet/Operations 只组合授权后的查询。每个子系统直接使用所需共享机制与集成客户端，不通过一个万能 Core 中转。原生集成不反向依赖业务子系统。跨子系统用例由应用装配层协调，详见第 8 节。

划分以业务行为为准，不以组件名称、进程、协议或 UI 菜单为准。同一个 vmagent 可以同时被 Collection 和 Infrastructure 管理，但字段和意图必须归唯一所有者。OpAMP 是传输协议，不是业务领域；Collector 使用 OpAMP 不代表 Collector Pipeline 归 Instrumentation。

#### 3.2 Instrumentation：应用探针管理子系统

管理应用内部的遥测产生行为。现有 APM Control Plane 是其首个实现。它拥有应用探针的身份、策略、配置发布和实际生效对账，不拥有业务 JVM 部署权限，也不接管独立采集器的 Pipeline。

| 模块 | 作用与拥有的状态 | 输入 → 输出 | 边界及失败责任 | 实施状态 |
| --- | --- | --- | --- | --- |
| Registry | 应用 Agent UID、归属、描述、版本、Capabilities 与最新观测 | 已认证 Agent 消息 → Org-scoped Inventory | 不负责认证材料颁发、策略选择或配置发布；身份冲突拒绝 | 已有，生产身份仍受 BLK-002 限制 |
| Policy | 应用侧插桩与 Head Sampling 规则、版本、绑定和选择器 | Agent 属性 + 策略定义 → 确定的策略版本 | 不直接生成网络消息、不负责 Collector Tail Sampling；不支持或冲突明确拒绝 | Java Sampling 已有；其他插桩策略待需求 |
| Config | 生成目标探针兼容的不可变配置快照、内容 Hash | 解析出的策略 + 探针能力 → ConfigRevision | 不拥有发布进度，不改变历史快照；不兼容不编译/发布 | Java ConfigMap 已有 |
| Release | 发布意图、冻结目标、批次、Assignment Desired、幂等与补偿回滚 | 授权发布请求 + ConfigRevision → 持久发布结果 | 不在数据库事务内执行网络发送；接受请求不等于应用成功 | 已有单 Agent、有限批次和显式回滚 |
| Reconcile | Agent 配置投递、重试、Observed/ACK 对账 | 当前 Assignment + 已认证回执/会话 → 发送意图和状态更新 | 旧 Hash/Generation 不覆盖新 Desired；保持 CAS；不修改策略 | 已有 HTTP/WS，生产 HA 待验证 |

Session 属于 OpAMP 传输运行时，Registry 保存的是身份与业务观测而非连接对象。现有 `cmd/server`、`internal/policy`、`internal/config`、`internal/storage/gormrepo` 共同实现这些逻辑职责，不能把表格误读为已经存在五个独立包。

代表用例：发布 checkout 服务的新 Head Sampling 策略。Handler 验证授权；Policy 确定版本；Config 编译；Release 冻结目标并事务提交 Desired；Reconcile 在事务之后下发并核对 Hash。旧 ACK、配置拒绝、离线重连和回滚沿用已有合同。涉及 Java JVM 实际采样的生效验证另需真实探针证据。

现有 `agent_instances`、`agent_assignments` 等仍由本子系统拥有。配置发布/回执的具体合同参考 [P2.3](../architecture/p2-reconcile-delivery.md)、[P2.5](../architecture/p25-policy-release.md)、[P3.3](../architecture/p33-explicit-rollback.md)。应用探针升级若要求重启业务进程，必须通过实际应用发布方授权，不授予本子系统重启 JVM 的隐式权限。

#### 3.3 Collection & Processing：遥测采集与处理管理子系统

管理监控接入、发现、拉取与推送式采集、遥测处理、过滤和路由。首期聚焦 Consul + vmagent 只读采集核对；Pipeline 等职责是 Collector 的候选扩展，不是首期必做功能。

| 模块 | 作用与拥有的状态 | 输入 → 输出 | 边界及失败责任 |
| --- | --- | --- | --- |
| Onboarding（监控接入） | 接入规则、被观测资源引用和期望监控范围 | 授权资源真源 + 接入规则 → 预期监控关系 | 不做 CMDB，不管理 MySQL/Redis 生命周期；不完整资源源不能推出删除 |
| Discovery（服务发现） | 发现源绑定、注册映射、注册所有权及协调 | 授权 Endpoint + 注册事实 → 注册核对或经授权的变更意图 | 不管理 Consul 集群、不擅自接管其他写入者；未确认所有权只读 |
| Target（目标关联） | Endpoint/Job/Expected Target 的身份及实际 Target 映射 | 原始发现标签、Job、运行观测 → 确定、未知或歧义关联 | 不靠 IP 或单标签猜测身份；不自研分片；歧义不得触发变更 |
| Scrape（拉取采集） | Scrape Job、采集周期、筛选、Relabel 与采集认证引用 | 采集规则 + 授权发现源 → 采集任务定义 | 不管理 vmagent 副本、镜像和进程；不直接写外部配置 |
| Pipeline（遥测处理） | Receiver、Processor、Exporter、处理和 Tail Sampling 规则 | 信号和处理策略 → 类型适配的 Pipeline 定义 | 不控制应用 Head Sampling，不管理 Collector 部署；待实际 Collector 接入 |
| Routing（数据路由） | 授权 Destination 绑定与遥测路由策略 | 信号 + 目的地使用授权 → 路由定义 | 不创建存储集群或授予租户使用权；路由和授权冲突明确拒绝 |
| Config（采集配置） | 配置编译、校验、版本、发布意图及实际生效核对 | Scrape/Pipeline/Route 定义 → 目标配置及发布结果 | 不模拟 Agent ACK，不拥有部署字段；实际 GitOps/Operator/OpAMP 执行按授权方式选择 |
| Coverage（监控覆盖） | 预期与实际关联、覆盖率口径及新鲜度判断 | 已确认 Target 集合 + 观测 → 分阶段覆盖结果 | 不将未知计为成功，不把 Consul 注册数当分母，不将 HA 副本重复计数 |
| Diagnosis（采集诊断） | 采集链路异常与证据，如未发现、Relabel 丢弃、采集失败、数据延迟 | 关联结果 + 运行和写入证据 → 可解释 Finding | 不推断 Consul Raft 故障根因，不自动扩容；通过已授权用例请求 Infrastructure 协作 |

首期应将紧密相关的 Discovery 读取、Target 关联、Coverage/Diagnosis 核对放在一个 `collection` 包内，避免把简单核对拆成多层 Service。只有稳定数据所有权或真实复用需求出现后再拆包。Onboarding 在权威资源源确认后实施，Pipeline/Routing/Config 写入在具体需求和安全契约确认后实施。

#### 3.4 Infrastructure Operations：可观测基础设施运维子系统

管理可观测组件的部署、运行与容量，而不是它们承载的租户采集策略。组件专用运维模块封装各自的健康、容量、变更规则及验证，不能用一个识别所有 Kind 的万能 Controller。

| 内部职责 | 输入 → 输出 | 状态归属与限制 |
| --- | --- | --- |
| Inventory | 受信部署身份 + 原生发现结果 → 部署/组件/实例视图 | 拥有可观测基础设施身份映射；Agent UID 由 Instrumentation 拥有，业务资源由资源真源拥有 |
| Observation / Topology | 组件原生 API、部署系统、运行指标 → 带时间和来源的快照 | 外部部署和原生状态仍是事实源；网络不可达不等于停止 |
| Health / Capacity | 运行观测、容量及服务质量证据 → 诊断或容量建议 | 按组件解释故障及容量，不修改租户采集策略 |
| Lifecycle | 授权变更 + 当前资源版本 → 具体部署操作意图及执行验证 | 拥有部署变更意图；实际写入服从 GitOps/Operator/HPA 字段所有权 |
| Automation | Finding + 运维策略 → 有界计划和受控 Operation | 具体安全检查、业务重试及成功标准由组件模块拥有；首期不自动执行高风险操作 |

按真实组件封装专业逻辑：`victoriametrics` 负责 VMCluster 拓扑、写入/查询/存储健康、容量及扩缩容安全；`consul` 负责集群、成员、Leader/Quorum 和维护约束；`vmagent` 负责工作负载、分片、副本、版本、运行容量；`collector` 在需要时负责独立 Collector 部署与生命周期。上述职责不要求每个组件再拆 Inventory、Health、Capacity 等包；优先由同一组件模块实现其完整用例。

#### 3.5 公共支撑与原生集成

| 模块 | 对外提供 | 明确不负责 |
| --- | --- | --- |
| Auth / Org | 认证、可信身份、资源/动作授权；首期受限静态凭证 | 业务策略、隐式跨 Org 权限、另建组织主数据 |
| AppConfig | 启动配置与受信连接输入解析 | 每个业务策略的持久真源、用户传入任意 URL |
| Connection | 授权访问路径解析、凭证引用、目标及出站约束 | 外部资源主键、组件业务规则；凭证不暴露给调用者 |
| Storage | storekit/GORM、事务及数据访问 | 万能 Resource/Policy 表、跨领域任意写入；具体领域拥有其事务语义 |
| Audit | 变更主体、动作、目标及证据的记录机制 | 决定操作是否成功；成功状态由业务拥有者写入 |
| Task（按需） | 持久任务领取、租约、调度、取消和执行恢复机制 | 理解所有组件或统一业务重试、补偿、验收规则 |
| Fleet / Operations View | 授权后的跨子系统组件和操作查询视图 | 第二份权威状态、执行变更、绕过各子系统授权 |

`integration/opamp` 负责 HTTP/WS 消息、Session、能力协商和投递传输；`integration/consul` 负责原生 Catalog/Agent API、ACL/一致性及外部响应解码；`integration/victoriametrics` 负责 vmagent/VM 的原生 API、目标/就绪/查询响应与版本差异；`integration/kubernetes` 负责 K8s API、对象标识、资源版本与字段更新；资源源集成只适配已确认的实际平台接口。它们均不负责策略决策、覆盖率、扩容判断或授予业务权限；外部弱数据须在边界解析，错误不泄漏敏感内容。

OpAMP 的跨领域扩展需要特别约束：当前 Agent Gateway 保持现状。未来 Collector 使用 OpAMP 时，可信身份与已授权的管理对象类型决定消息交给哪一个业务所有者；Collector Pipeline 的 Desired/Observed 仍归 Collection，不得复用 Java Assignment 冒充 Collector 配置。只有第二个实际 OpAMP 消费者出现后，才提取可复用的会话和投递机制，且需验证 UID 归属、重连、ACK 路由和跨类型拒绝。

#### 3.6 跨子系统责任矩阵

| 业务行为 | 唯一业务拥有者 | 协作与禁止事项 |
| --- | --- | --- |
| Java Agent 注册、插桩、Head Sampling、配置下发 | Instrumentation | 通过 OpAMP；不可隐式重启业务进程 |
| 资源监控接入、Consul 注册、Target 映射、Scrape Job | Collection & Processing | 使用授权的采集组件/发现连接；不改部署副本 |
| Collector Pipeline、Tail Sampling、过滤、Remote Write 路由 | Collection & Processing | 使用已授权 Destination；不修改存储部署或 Agent 采样 |
| vmagent/Collector 部署、分片、副本及升级 | Infrastructure Operations | 必要时读取采集质量验证；不直接改采集策略 |
| Consul 集群成员、Raft、运行健康 | Infrastructure Operations | 只读取必要注册可用性；不接管租户注册 |
| VMCluster 容量、Retention、扩缩容 | Infrastructure Operations | 若影响租户留存或路由，须按真实平台政策和授权协调，不隐式修改 Collection 配置 |
| 租户数据路由使用权、平台共享资源授权 | 平台 IAM/资源授权权威 | 各子系统消费授权事实，不自行授予权限 |
| 全局组件及操作视图 | Fleet / Operations View | 读取各拥有者的授权结果，不写业务状态 |

跨域只读协作不改变状态归属。相同外部 CR 的不同字段也必须具有唯一合法写入方（见第 6 节）。例如 Infrastructure 扩容 vmagent 可以读取 Collection 的采集质量，但不能为了使扩容验收通过而擅自降低采集周期或过滤数据。

### 4. 领域身份、作用域与权威来源

#### 4.1 平台和组织边界

Org 仍为现有平台的组织级租户与授权边界，复用可信数值 `org_id`（Go int64 / SQL BIGINT），不新建组织主数据。

| 作用域 | 资源示例 | 候选权限边界 |
| --- | --- | --- |
| Platform Scope | 多 Org 共享的 VMCluster、Consul、vmagent 工作负载 | 明确的平台运维角色和资源授权；读取全局拓扑与变更须分别授权 |
| Org Scope | Agent、被观测资源、采集策略、授权 Target | 来自平台 IAM 的可信 Org 与资源/动作授权 |
| 共享资源关联 | Org 可使用的平台集群、采集组或写入目的地 | 由平台显式分配或授权；使用权不赋予集群运维权 |

同一共享集群只维护一个权威部署身份，不能为每个 Org 复制成可独立执行扩容的资源。Org 用户只能看到自身被授权的监控接入与必要的组件关联，不能直接获取包含其他 Org 数据的原始 Catalog/Targets、地址、配置或凭证。平台管理员的跨 Org 查询和变更也需要独立授权及审计，不能用 `org_id=0`、空 Org、Agent 自报标签或 Consul metadata 作为隐式提权。

当前静态 Credential 认证不足以提供上述生产权限。首期允许受信运维配置中明确授权的单 Org、单一连接范围进行只读验证；如果无法证明外部响应全部处于该范围，则拒绝接入或仅在受控实验环境使用。共享资源授权与 IAM 方案仍待确认，不以此文替代 ADR-001 或解除 BLK-002。

#### 4.2 逻辑资源身份

| 概念 | 权威身份及含义 |
| --- | --- |
| Connection | 经授权的访问路径及凭证引用；有稳定连接 ID，但连接地址或凭证不构成外部资源身份 |
| Managed Deployment | Infrastructure 识别的逻辑部署单元；由稳定部署系统标识和原生对象身份确定 |
| Managed Cluster | 仅在外部系统存在集群语义时使用，例如 VMCluster 或 Consul Cluster |
| Managed Component | 实际可管理的工作负载或组件组；在其权威部署范围内具有稳定原生 ID |
| Managed Instance | 组件的运行实例；如 Kubernetes Pod UID。实例重建可产生新身份，部署身份不必改变 |
| Agent Instance | 沿用 (org_id, instance_uid)；Instrumentation 子系统独占该身份 |
| Monitored Resource | Org + 资源真源 ID + 稳定外部资源 ID；仅保存监控接入所需引用 |
| Scrape Endpoint | Monitored Resource + 稳定 endpoint ID；地址/端口/路径可变化 |
| Scrape Job | Collection 所拥有的采集任务；有稳定 job ID 和生效配置版本 |
| Expected Target | 已授权的 Endpoint 与 Scrape Job 的关联；代表一个应执行的采集关系 |
| Registration | 外部注册作用域内的原生注册键；Consul 需包含实际适用的 partition、namespace、DC、node、service ID |
| Collection Group | 采集职责与 Infrastructure 管理的工作负载之间的引用；不重复定义组件身份 |

Deployment、Cluster、Component 是候选逻辑概念，不要求全量建表，也不要求所有资源形成固定三层树。单个可观测组件可以没有 Cluster；独立实例可以直接来自受信配置。Fleet 不改变 Instrumentation 的 Agent ID。Connection 可以更换端点或凭证，也可能有多条路径到同一个外部资源；不得因路径变化自动创建第二个权威部署。

新增持久身份前必须确认外部来源可提供稳定 ID。不得以 IP、显示名称、连接会话或单一标签猜测全局身份；无法可靠关联的资源应显示为未知，不自动合并或触发变更。

#### 4.3 状态归属

| 事实或意图 | 权威来源 / Control Plane 责任方 |
| --- | --- |
| 主机/中间件存在性 | 实际资源管理平台（待确认）；Collection 只同步必要引用 |
| 期望采集关系、采集策略 | 经授权的资源源及 Collection 规则 |
| Consul 实际注册 | Consul，区分原始写入者；Collection 管理授权注册映射 |
| 实际发现和采集 | vmagent；Collection 负责解释采集观测 |
| 实际写入和数据新鲜度 | VictoriaMetrics 查询与写入证据；Collection 负责端到端接入判断 |
| 部署、拓扑、副本及运行状态 | Kubernetes/实际部署系统和组件原生状态；Infrastructure 负责运维判断 |
| Agent 配置意图及回执 | Instrumentation 的 Agent Assignment 与 OpAMP，维持现有事务和状态机 |
| 操作意图及审计 | 发起操作的业务领域；共用存储/审计机制可以保存记录，不拥有业务决策 |

跨领域读模型不能成为新的 Desired 真源。若保存观察快照，必须附来源、观测时间、是否完整及适用范围；同步失败不得覆盖最后一次成功快照的内容和时间。最后尝试时间、最新成功时间及错误原因分别记录，过期或失败不能自动解释为资源停止或消失。

## Control and Data Flows

### 5. Consul 与 vmagent 的纵向闭环

```mermaid
flowchart LR
    SRC["Resource source"]
    E["Collection: expected targets"]
    CR["Consul registration"]
    VMA["vmagent discovery / scrape"]
    EX["Exporter / monitored endpoint"]
    VM["VictoriaMetrics"]
    VIEW["Collection: observed reconciliation"]
    SRC --> E
    E -. "Authorized registration (later)" .-> CR
    VMA -->|"Native SD query"| CR
    VMA -->|"Scrape"| EX
    VMA -->|"Remote Write"| VM
    E --> VIEW
    CR -. "Read observation" .-> VIEW
    VMA -. "Read observation" .-> VIEW
    VM -. "Data freshness (later)" .-> VIEW
```

该图为候选业务流程，不代表生产部署已核实。vmagent 直接访问 Consul、Exporter 和 VictoriaMetrics，不经过 Control Plane。Collection 对比资源真源提供的预期关系和各阶段实际观测；写注册、改配置与入库验证分增量实施。

#### 5.1 跨系统目标关联

例如 MySQL 实例的监控端点需要经过资源真源、Consul 注册、Scrape Job、vmagent relabel 及 Remote Write 后才能定位后端序列。一个端点可被多个 Job 采集；HA 多副本和分片也可能出现多份观测。

候选关联合同如下：

| 环节 | 关联依据 | 不可靠时的处理 |
| --- | --- | --- |
| 资源 → Endpoint | 资源真源的稳定 resource ID / endpoint ID | 未提供稳定身份则暂不建立自动管理映射 |
| Endpoint → Consul | 经核实的完整 Registration 键及 endpoint 映射 | 同地址或同 service name 不足以证明相同 |
| Consul → vmagent | 原始发现标签、Job、生效配置及必要的稳定标识映射 | Relabel 删除或改写标识导致歧义时标记 UNKNOWN/AMBIGUOUS |
| vmagent → VictoriaMetrics | 目标标识在 relabel/remote write 后仍可核实，并有可信的存储租户路由和查询证据 | 不具备映射契约时不宣称入库覆盖率 |

若拥有采集配置写权，可以评估保留稳定、低基数的资源/端点标签；是否引入标签、命名及保留策略须结合现有标签规范和数据规模验证，不能为了关联自动向全部时序增加高基数标签。对既有配置只能可靠关联时才归并；猜测结果不参与注销、自动修复或覆盖率成功计数。

#### 5.2 独立状态维度与覆盖率

分别记录 expected、registered、discovered、active scrape、last scrape outcome、ingestion freshness。每项状态都有适用对象、观测来源、时间和完整性，不能用单一递进枚举覆盖不同事实。Ready、已注册、已发现、采集成功和已入库具有不同含义。

设 E 为同一 Org、选择范围和生效策略版本下的预期 Target 集合（Endpoint × Job，或经过明确约定的资源级统计口径）。每项覆盖率的分子只包含 E 内满足对应条件、观测新鲜且身份关联确定的去重 Target。注册覆盖率、发现覆盖率、采集成功覆盖率、入库覆盖率分别计算；HA 副本不会扩大分子或分母。若业务要求所有副本或分片健康，应单独提供该维度，不能混用至少一个副本成功的口径。

- E 不存在、为空、来源不完整或过期时，覆盖率不可计算（空集合与未知分别展示），不得报告 100%。
- E 有效时，若部分实际观测未知，显示已确认成功 / E 以及未知数量，并标记结果为部分证据；未知不计成功，也不伪装成确定失败。
- 无权威资源源时，MVP 只能提供已发现范围的采集状态核对，不宣称全量监控覆盖率。
- 存储数据验证需要可信租户路由、稳定标签及符合 Job 周期的数据新鲜度窗口。没有这些契约时，入库状态保持未知，不以 Remote Write 请求成功代替查询证据。

#### 5.3 Consul 所有权与删除安全

首期只读核对，不假设 Control Plane 是已有 Consul 注册的写入者。Consul Agent 注册与 Catalog 注册不等价；必须使用实际注册所有者的 API 和一致性契约，不直接覆盖 Agent 维护的记录。

未来允许注册写入前，需有明确的注册 ownership、授权连接、稳定幂等注册键、可信删除事件或可证明完整的源快照、影响范围限制、执行后读回和审计。超时、分页中断、ACL 过滤、部分结果、未证实的空快照或关联歧义均不能推断目标已删除。仅对确认属于 Control Plane 管理的记录执行注销；外部所有记录默认只读。合法的全量删除也需要确认其来源、范围及安全限制，不能由一次空查询直接触发。

上游接口验证输入：
- [Consul Agent Service API](https://developer.hashicorp.com/consul/api-docs/agent/service)
- [Consul Catalog API](https://developer.hashicorp.com/consul/api-docs/catalog)
- [vmagent](https://docs.victoriametrics.com/victoriametrics/vmagent/)
- [VictoriaMetrics Operator VMAgent](https://docs.victoriametrics.com/operator/resources/vmagent/)

部署版本、实际可用 API、Consul ACL 可见范围及当前写入方仍待核实。Control Plane 不重写服务发现协议或 vmagent 分片算法。

### 6. 状态收敛、配置与运维操作

#### 6.1 按真实执行方式组织

| 执行方式 | 实例 | 最小实现与失败边界 |
| --- | --- | --- |
| 持续协调 | Agent 配置、授权注册差异 | Instrumentation 复用现有 Agent Reconciler；新写入先持久化意图再执行外部 I/O，随后核对实际状态 |
| 只读/周期观测 | vmagent 状态、Consul 核对、容量趋势 | 受信连接 + 有界请求；先按需读取，证明轮询/批量需求后再增加调度和快照 |
| 有限操作 | 配置变更、扩容、升级 | 业务领域制定具体计划和验收；存在跨重启任务后引入持久状态及执行恢复 |

现有 Agent Release 不改为通用发布表。配置版本、下发、ACK 与业务生效具有独立语义；vmagent 的文件配置、Kubernetes CR 或 GitOps 不模拟 OpAMP ACK。第二种实际配置发布实现出现后，仅抽取经验证稳定的共性，例如审计、幂等键及任务执行机制。

#### 6.2 单一写入责任

GitOps 为配置权威时通过其既有流程提交变更；Operator 管理 CR 时仅修改授权字段，不直接接管 Pod。HPA、Operator、GitOps 与 Control Plane 可能操作同一资源，必须按字段明确唯一权威写入方。例如采集策略与副本可能位于同一 CR，但两个领域不能提交相互覆盖的完整对象。使用部署系统支持的版本前置条件和字段级变更；写入权冲突或未知时拒绝，不建立控制循环互相覆盖。

#### 6.3 有限操作的结果与恢复

第一个实际 Operation 优先选择可验证、低风险的 vmagent 配置变更或无状态组件扩容，具体由部署方式及写入权决定。候选状态：PENDING → VALIDATING → EXECUTING → VERIFYING → SUCCEEDED；前置不满足为 REJECTED，确认失败为 FAILED，外部请求结果无法确定为 UNKNOWN_OUTCOME。

同一操作意图携带目标身份、动作类型、预期绝对状态、资源版本、发起者及幂等键；相同目标上的冲突操作串行化。接受请求、外部提交成功与业务验收成功分别记录。对于副本变更使用期望副本数，不使用盲目累加。

外部超时或进程在请求后崩溃时，必须先读取当前对象及部署状态，才能判断是否已执行、是否可以继续或需要人工介入。若无法可靠读回或存在其他写入者，不得自动重复执行。即使副本数已经满足，也需要依组件特定合同验证就绪、写入/查询或采集质量；未验证不得标记 SUCCEEDED。对于跨重启执行器，持久意图、并发控制、执行所有权及恢复合同先于自动重试；具体实现由首个真实操作决定。

vmstorage 缩容、Consul Raft 成员变更等高风险操作排除出 MVP，不提供通用自动回滚。Control Plane 本身不可用时，Operator/GitOps 与已有数据面继续独立运行。

### 7. 连接、安全和部署边界

Connection 代表可信访问路径，不是任意 URL，也不是被管理资源身份。候选输入包含明确的资源作用域、连接 ID、外部系统类型、目标地址、权限范围与凭证引用。首期由受信运维配置提供，HTTP 用户不能直接传入待请求地址或凭证。先鉴权、查找授权资源，再发起对应组件的固定 API 请求；未经授权或配置非法时不产生外部请求。

生产连接须使用 TLS/ACL 与最小权限，限制出站网络及解析后的目标地址、防止 DNS/重定向绕过、限制请求时长/并发/响应大小、避免泄漏凭证和上游原始错误正文。私有地址可能是合法管理地址，不能使用简单的全局私网拒绝替代明确的出站授权。读权限与写权限分离。共享连接的外部 ACL 范围必须能够满足平台/Org 授权；不能将 ACL 过滤或无权访问解释为资源不存在。

目前优先采用能够验证的一种直连部署，不提前开发 Regional Connector。如果实际机房、VPC 或 Kubernetes 网络无法直达，再评估区域连接器的身份、传输和失败边界。连接拓扑变化不应迫使 Collection 重新实现 Consul 或 vmagent 的业务逻辑，但该扩展性尚未经实际迁移验证。

### 8. 存储、代码演进及公共机制

延用 storekit + GORM、PostgreSQL/MySQL 同合同、datafox-schema Admin domain Go DSL；迁移单执行者独立运行。不新增本地 Goose 迁移或运行时 AutoMigrate。当前 Agent 表、数值 Org ID 与复合引用约束保持不变。未来平台作用域与 Org 作用域的物理存储由 IAM/资源身份合同决定，不用虚假 Org ID、NULL 隐式授权或未经证实的复制表规避。

数据库只保存真实需要的持久管理意图、权威身份引用、必要观测快照与操作记录，不保存全部高频心跳、每次 scrape 状态或完整时序历史。Fleet 优先按需读取授权后的领域视图；不为统一展示提前建立第二份资产主表。只有数据规模和调用需求证明需要时再引入派生索引或缓存，并明确失效、来源和重建方式。

首个只读切片可在运维配置中声明一个授权的实例和连接，不必新增 SQL 表。跨资源源关联与注册持久化在稳定身份确认后再设计，迁移必须通过两种数据库的合同测试。

#### 8.1 Go 工程结构与落点

逻辑架构不要求一对一映射为 Go Package。当前已存在的文件位置不在此提案中改变。以下目标目录是开发导航；标记「候选」的目录仅在对应真实用例需要时创建。

```text
apm-control-plane/                当前仓库名；后续可单独评估改名
├── cmd/
│   ├── server/                   已有：HTTP/OpAMP 入口、依赖装配和生命周期
│   └── testagent/                已有：协议验证客户端
├── internal/
│   ├── instrumentation/          候选：现有 Agent 业务边界的最终归属
│   │   ├── registry/             Agent 身份、Inventory
│   │   ├── policy/               插桩与 Head Sampling
│   │   ├── config/               不可变配置编译
│   │   ├── release/              发布意图、Assignment Desired、批次
│   │   └── reconcile/            配置投递与 ACK 对账
│   ├── collection/               新用例首先落在此包
│   │   ├── onboarding/           候选：接入规则与资源引用
│   │   ├── discovery/            候选：发现源及注册协调
│   │   ├── target/               候选：身份映射与实际关联
│   │   ├── scrape/               候选：Scrape Job 定义
│   │   ├── pipeline/             候选：Collector 处理规则
│   │   ├── routing/              候选：授权目的地路由
│   │   ├── config/               候选：采集配置发布
│   │   └── coverage/             候选：覆盖率与采集诊断
│   ├── infrastructure/           候选：真实组件运维用例
│   │   ├── inventory/            候选：部署身份与观测
│   │   ├── victoriametrics/      集群专用容量、健康与生命周期
│   │   ├── consul/               集群专用健康与维护
│   │   ├── vmagent/              采集工作负载运行与部署
│   │   └── collector/            独立 Collector 部署
│   ├── integration/
│   │   ├── opamp/                候选：有第二个消费者时提取传输
│   │   ├── consul/               首期：原生 API
│   │   ├── victoriametrics/      首期：vmagent/VM 原生 API
│   │   ├── kubernetes/           候选：实际部署确认后新增
│   │   └── resourcesource/       候选：实际资源源确定后命名
│   ├── auth/                    已有：认证；后续平台授权
│   ├── appconfig/               已有：启动及受信配置
│   ├── connection/              候选：连接授权与解析
│   ├── storage/gormrepo/         已有：持久化及现有 Agent 事务
│   ├── policy/                   已有：Agent Policy，暂留原处
│   ├── config/                   已有：Java 编译，暂留原处
│   ├── audit/                    候选：第二个实际审计使用者后提取
│   ├── task/                     候选：长周期执行需求后提取
│   └── fleet/                    候选：跨子系统读视图
├── configs/                     受信部署配置
└── docs/                        工程治理及架构说明
```

现有代码归属映射：

| 现有路径 | 对应逻辑职责 | 迁移要求 |
| --- | --- | --- |
| [cmd/server/main.go](../../cmd/server/main.go)、[ws_push.go](../../cmd/server/ws_push.go) | OpAMP 运行时、Agent Registry、API 装配 | 保留原路径和连接行为；第二种协议消费者出现后才评估拆出 |
| [internal/policy/policy.go](../../internal/policy/policy.go) | Instrumentation / Policy | 原处继续开发，不为目录对称搬迁 |
| [internal/config/java_sampling.go](../../internal/config/java_sampling.go) | Instrumentation / Config | 保留 Java 编译与确定性 Hash |
| [gormrepo/store.go](../../internal/storage/gormrepo/store.go) | Agent Inventory 与数据库连接 | 保留 Org UID、事务和 Schema 预检 |
| [gormrepo/releases.go](../../internal/storage/gormrepo/releases.go)、[rollouts.go](../../internal/storage/gormrepo/rollouts.go)、[rollback.go](../../internal/storage/gormrepo/rollback.go) | Instrumentation / Release | 保留事务边界及状态语义 |
| [gormrepo/reconcile.go](../../internal/storage/gormrepo/reconcile.go)、[cmd/server/reconcile.go](../../cmd/server/reconcile.go) | Instrumentation / Reconcile | 保留 ACK、CAS 与离线恢复 |

首期只读采集用例建议最小代码增量：在现有 server 新增一个经过授权的采集核对 Handler，在 `internal/collection` 实现该用例，在 `internal/integration/consul`、`internal/integration/victoriametrics` 实现需要的原生读取操作，复用 auth/appconfig。初期可以直接使用受信运维配置的连接，无需立即创建 connection、fleet、infrastructure、task、audit 新包和 SQL 表。具体 HTTP 路径与请求结构须由正式合同确定。

#### 8.2 依赖规则和对外契约

| 调用边界 | 允许依赖 | 禁止依赖 |
| --- | --- | --- |
| cmd/server / 应用装配 | 子系统用例、认证、具体集成与存储实现 | 在 Handler 中实现策略解析、目标关联、容量判断或跨表业务事务 |
| 子系统业务用例 | 自身内部模块、所需共享机制、窄集成接口/具体客户端 | 直接写其他子系统私有表、引用其未公开实现、循环 import |
| 跨子系统协作 | 经授权的只读语义契约；需要变更时调用拥有者公开用例 | 共享可变领域对象、绕过拥有者事务或写入权 |
| 集成模块 | 第三方 SDK、标准库、受限连接/配置及协议类型 | 业务策略、租户授权推断、跨组件自动修复 |
| 公共支撑 | 自身基础设施依赖 | Instrumentation、Collection、Infrastructure 的具体策略及业务状态机 |
| Fleet / Operations View | 各子系统已授权的只读查询 | 执行变更或直接查询未授权原始记录 |

这些是目标依赖约束，不要求立即搬迁已有耦合。跨域依赖通过消费方需要的最小契约或应用装配完成；不要求所有领域对外提供统一接口。若 Collection 需要读取组件身份，而 Infrastructure 操作又需要采集质量，分别由装配层注入授权后的查询能力，不让两个 Go 包相互 import。

下列为候选语义契约，用于确定职责，不是已存在的 API 或要求立即声明的 interface：

| 用例 | 所有者 | 必要输入 → 输出 | 失败语义 |
| --- | --- | --- | --- |
| PublishSampling | Instrumentation | 可信 Org/调用者、策略及目标 → 已提交 Release 引用 | 不兼容或冲突拒绝；不以提交代替应用 |
| InspectCollection | Collection | 已授权的采集组/实例和范围 → 关联结果、采集状态、观测时间及完整性 | 无权限不发出网络请求；部分响应标记未知 |
| AssessCoverage | Collection | 同一范围及策略版本的预期 Target 与观测 → 分阶段覆盖率与未知数量 | 未知/空分母不可计算；身份歧义不计成功 |
| GetDeployment | Infrastructure | 已授权的部署标识 → 组件身份与状态观测 | 不存在与不可达分开；不泄漏其他 Org |
| PlanScaleOut / ExecuteScaleOut | Infrastructure | 目标、绝对副本数或规划约束、权限与资源版本 → 计划或持久操作 | 计划不执行；结果未知先核对；不盲目重试 |

对外 DTO 只暴露用例需要的语义值，不暴露 Consul SDK 对象、Kubernetes CR 全量内容、OpAMP Protobuf、GORM model 或数据库连接。共享的外部标识须携带明确类型和作用域；不使用万能 JSON Map 作为业务契约。必要的外部解析、授权和错误映射集中在边界，不要求可信内部调用重复检查。

#### 8.3 开发规则：如何判断新功能应该放在哪里

先判断新功能改变的是应用遥测行为、采集/处理行为还是基础设施运行状态，再确定哪个子系统拥有该意图；之后按具体用例决定模块，不按使用的第三方 API 分类。

| 新需求 | 应修改的业务模块 | 可调用的集成 | 不应修改 |
| --- | --- | --- | --- |
| Java Agent 新增采样规则 | Instrumentation / Policy、Config | 现有 OpAMP 投递 | Collection、VM 集群运维 |
| 新增 Redis/MySQL 监控端点 | Collection / Onboarding、Discovery、Target | 实际资源源、Consul、vmagent | Agent Policy、Consul Raft |
| 调整 vmagent 采集周期或 Relabel | Collection / Scrape、Config | 实际配置权威或原生 API | Infrastructure 副本语义 |
| 新增 Collector Tail Sampling | Collection / Pipeline、Config | Collector 配置传输（可能为 OpAMP） | Java Sampling |
| 扩容 vmagent 或 VMCluster | Infrastructure 对应组件模块 | Kubernetes/实际部署系统 | Collection 策略、Agent Assignment |
| 修改 Consul ACL/HTTP 协议适配 | Connection/集成边界（按实际变更归属） | Consul SDK | 采集覆盖率定义、业务资源身份 |
| 新增跨组件全局清单 | Fleet View | 各子系统授权查询 | 权威身份和 Desired 写入 |

编排函数优先使用顺序清晰的线性主路径：授权与配置查找 → 边界解析 → 业务计算 → 必要持久化/外部读取或执行 → 结果及验证。前置错误立即返回，不为提前失败做重复 I/O；涉及多阶段编排时使用连续编号的简短中文注释。单一用例内部的小步骤无需独立 Service、Factory 或接口；出现真实第二调用者、稳定复用或独立复杂度边界时才提取。

#### 8.4 三条调用流程及测试边界

**应用采样发布（现有合同）：** Admin Handler → Policy Resolver → Java Config Compiler → Release 事务 → OpAMP 投递 → ACK Reconcile。关键测试是授权、幂等、原子提交、旧 ACK、重连、灰度和回滚；不改变现有协议及 Schema。

**采集状态核对（首期候选）：** Admin Handler → 查找受信采集连接及权限 → Collection 调用 Consul/vmagent 原生客户端 → 解析注册和实际 Target → 关联与诊断 → 返回授权范围的结果及观测完整性。首次只读切片无写入、无自动注册、无总体覆盖率承诺。必要测试：跨 Org 拒绝时零外部请求，正常/丢弃/采集失败/歧义/超时、部分结果不当作不存在，真实 Consul+vmagent 可重现。

**基础设施扩容（后续候选）：** 授权请求 → Infrastructure 具体组件模块读取部署版本和容量 → 生成绝对目标及前置检查 → 持久意图 → 通过实际写入权威提交 → 读取部署及服务质量验证 → 审计结果。若需要采集质量证据，通过 Collection 公开的只读结果获取，禁止回写采集策略。必要测试：版本冲突、并发操作、外部提交后响应丢失、重启恢复、未验证不成功、数据面继续工作。

单元测试验证模块自己的纯业务判断；集成测试验证外部协议、真实组件和持久化合同；跨子系统测试只验证确实存在的用例契约与故障边界。现有 Agent 双数据库合同和 Go 回归保留。示例流程是候选设计或注明的既有合同，不是本次执行结果。

### 9. 实施顺序与验收草案（非正式 ExecPlan）

以用户可见的纵向闭环为阶段交付，不把探测工具的技术完成当作业务验收。每一阶段仅引入下一步真实需求所需的模块与数据。

| 增量 | 交付及前置条件 | 验收 / 停止条件 |
| --- | --- | --- |
| A：治理与范围 | 正式 Design/ExecPlan；确认实际部署、资源真源及授权边界 | 使用锁定 RepoHarnessKit 创建、激活适用 Spec 并验证；保持既有安全门禁 |
| B：只读采集 MVP | 在一种真实部署中查询指定 vmagent 的有效/丢弃 Targets、关联授权的 Consul 注册及采集结果；可复用 readiness 技术验证 | 真实 vmagent + Consul 集成；正常、未发现、被 Relabel 丢弃、采集失败、歧义、超时/过期、跨 Org 零外部请求；无真源时不报告总体覆盖率 |
| C：预期与实际核对 | 接入一种已确认的主机/中间件真源，建立稳定 Endpoint × Job 关联及覆盖率；逐步核对 VictoriaMetrics 数据新鲜度 | 缺注册、重复副本、分片、源不完整、空集合、缺失稳定标签、后端数据延迟；故障时已有采集不受影响 |
| D：基础设施只读与诊断 | 按需要补齐 VMCluster/Consul/vmagent 部署、实例状态、写入积压及容量证据；Fleet 组合授权后的读视图 | 实际组件/部署系统、重启和不可达测试；不将 readiness 当端到端健康 |
| E：受控注册/配置变更 | 确认 ownership、IAM、数据范围及实际配置权威，实施一个已授权变更 | 无越权写入、幂等、冲突、完整性、删除限制、外部未知结果、重启恢复、执行后验证；须先解除适用的安全阻塞 |
| F：自动化运维 | 一种有安全边界的容量或运维操作 | 绝对目标、前置检查、资源版本、单写入责任、并发限制、恢复及真实服务质量验证 |

所有涉及现有 Agent 合同的改动需通过其 API、ACK、CAS 和重启回归；新增 Schema 时验证 PostgreSQL/MySQL。尚未确认部署方式或权威源时，可以使用真实组件的隔离集成环境验证读取机制，但不得将实验部署当作实际生产拓扑。不得为完成路线表而提前建空包、数据库表和统一执行框架。

#### 9.1 变化与反例

以下为静态推演，不是已执行的变更实验。

| 场景 | 预计变化归属 | 不应受影响 / 验证 |
| --- | --- | --- |
| 新增 Redis 监控端点 | Collection 的资源接入和关联 | Agent 发布、Consul 集群运维不变；验收重复注册与稳定 ID |
| vmagent 从 VM 迁移到 Kubernetes | Infrastructure 的部署观察/执行，必要时更新 Collection Group 引用 | Scrape Job 和注册身份不因访问路径变化而重建；验证旧/新实例及目标关联 |
| Java Agent 新增采样策略 | Agent 策略、配置编译及既有发布合同 | Collection 与 Infrastructure 不理解新 Sampling JSON；复用 Agent 回归 |
| Consul 或资源源只返回部分数据 | Collection 的观测失败/完整性处理 | 无批量注销、无虚假覆盖率、数据面继续采集；故障注入 |
| 扩容 API 请求超时但外部已经提交 | Infrastructure 的具体操作核对与恢复 | 不重复增加副本，不误报成功；模拟响应丢失后实际状态读取 |

若上述变化需要所有领域同步理解同一 provider 语义，说明边界仍需调整。若实际部署是共享资源或无法获得稳定 Target ID，则相应生产功能受阻，不以额外通用层掩盖事实缺口。

## Alternatives, Open Questions, and Revisit Triggers

不选择六个平级功能服务、万能 Resource/Release 引擎或立即拆微服务：它们会分散同一业务的所有权并引入未证明的协调成本。保留模块化单体，以实际部署、共享授权及稳定目标身份的验证结果决定是否调整边界。

### 10. 待决策及生产门禁

| 未知项 | 影响 | 临时约束 |
| --- | --- | --- |
| vmagent/VMCluster 运行在 K8s、VM 或混合部署 | 身份、分片、配置及扩容执行方式 | 首期只读；先验证一种实际部署 |
| 主机/中间件端点真源、稳定 ID 与标签规则 | 关联可靠性、覆盖率、删除 | 无权威源不报总体覆盖；关联歧义不触发变更 |
| Consul 版本、DC、namespace/partition、ACL、注册方 | 原生注册键、可见范围、唯一写入权 | 未明确前不写、不删、不接管 |
| 平台 IAM、共享集群与 Org 使用关系 | 资源授权、跨 Org 观测泄漏及重复执行 | 单 Org 受控只读；保留 BLK-002；未批准前不开放生产变更 |
| 网络拓扑、TLS、出站访问与凭证轮换 | SSRF、访问控制及故障隔离 | 仅允许已授权目标；不自研区域连接器 |
| 调用规模、观测频率、容量及 HA 目标 | 调度、缓存、并发、任务恢复 | 不预设吞吐/SLO、不宣称 HA；以实际需求决定 |

### 11. vmagent readiness 技术验证（历史证据）

上一版 B1 readiness 实验是本次候选 Integration Client 的技术输入，不是完整 Fleet/Collection MVP，也不构成正式验收证据。

#### 11.1 上游源码

用户的 VictoriaMetrics 仓库在 [`master@2aecca1163c1c317c76b8733adc1223a558c9252` vmagent main.go](https://github.com/XiaoWeiKIN/VictoriaMetrics/blob/2aecca1163c1c317c76b8733adc1223a558c9252/app/vmagent/main.go) 中，`/ready` 在 PendingScrapeConfigs 大于零时返回 HTTP 425，否则返回 200 与 OK。Readiness 仅表示采集配置初始化，不证明 Target UP、Remote Write 正常或数据已入库。实际部署版本尚未确认。

[目标状态实现](https://github.com/XiaoWeiKIN/VictoriaMetrics/blob/2aecca1163c1c317c76b8733adc1223a558c9252/lib/promscrape/targetstatus.go) 的 WriteAPIV1Targets 返回 status、data.activeTargets 和 data.droppedTargets。全量目标拉取不混入高频 readiness 探测，具体 API 契约须按运行版本验证。

#### 11.2 候选探测合同

受信实例连接校验与授权 → 有超时、禁止自动重定向的固定 GET /ready → 解析并返回观测。请求先通过 Org/资源授权，前置失败不发起外部请求。不返回上游错误正文或凭证。按需读取即可，不预设后台轮询、缓存或任务系统。

| 返回条件 | Readiness | Reason |
| --- | --- | --- |
| HTTP 200 且正文符合 OK 契约 | READY | 空 |
| HTTP 425（已核实上述源码版本） | NOT_READY | SCRAPE_INITIALIZING |
| 请求超时、网络错误 | UNKNOWN | REQUEST_FAILED |
| HTTP 200 但正文异常/过大 | UNKNOWN | INVALID_RESPONSE |
| 403、503、302 或其他未确认状态 | UNKNOWN | UNEXPECTED_HTTP_STATUS |

NOT_READY 不等于进程停止，UNKNOWN 不等于 NOT_READY。425 的解释需匹配真实部署版本，未知版本不猜测。若以后保存历史快照，失败不能覆盖最后成功观测。现有 Agent API 和 OpAMP 路径不变，新 API 由正式 Design 定稿。

#### 11.3 独立本地实验及验证边界

上一轮在独立临时 Go module 中用标准库 net/http 和 httptest 实验上述状态分类。未接入仓库生产代码；没有调用真实 vmagent、Consul 或其他网络服务。

环境：Go 1.23.2 linux/amd64。实际运行 `GOTOOLCHAIN=local go test -race -v ./...`，测试输出 PASS（该独立 module）；随后单独运行 `GOTOOLCHAIN=local go vet ./...`，退出码 0。验证场景包括正常 200、425、403、503、伪装为 200 的登录页、超大响应、重定向拒绝、连接失败、请求超时、非法 URL。重定向目标在测试中不应收到请求。实验文件 SHA-256：
- go.mod: a9daa61de4a981f2251e0453cef487420f57a476b89f84e81958754640d9349a
- probe.go: c58927ae6793750647d545f7e0a4c1f8bffcb67200af125a813a2bc892cf7bd7
- probe_test.go: 89697f029b86327cd273a078020efc28fa2e72e641fc676a9e9c90378bb03454

这些是独立实验的执行记录，源码由上一轮交付附件提供；不是当前仓库 CI、不是仓库 Go 1.25 兼容性验证、不是正式验收证据。实验不包含真实 Org/IAM、持久化、凭证注入或部署发现。生产集成仍须完成上述合同与真实 vmagent 验证，另测跨 Org 拒绝且零外部请求、Control Plane 停止时采集继续，以及现有 APM 回归。

### 12. 工程治理与修订验证

主分支已通过 [PR #28](https://github.com/XiaoWeiKIN/apm-control-plane/pull/28) 升级 RepoHarnessKit v0.15.5，EngineeringSpecifications 保持 1.9.0，adaptive 治理模式不变。升级的 [CI 验证](https://github.com/XiaoWeiKIN/apm-control-plane/actions/runs/46433720777) 不代表本文修订或新增业务已通过验证。

本次修订依据上一版架构评审、两个业务领域与三个子系统的进一步研究、实际 APM 源码以及 RepoHarnessKit v0.15.5 的 architecture-design / design-documentation 指导。适用的锁定规范包含 Semantic Naming、Data Boundaries、Implementation Simplicity、Technical Documentation 和 Derived Explanation Integrity。本修订由官方 designctl 登记；review_ready 仅表示可供精确修订评审，不代表已批准。正式实现须另行激活适用代码规范并验证。未修改既有批准记录。

本文件是新架构的单一设计入口；原开发者提案路径仅保留导航。按[工程工作流](../PROJECT_WORKFLOW.md)完成本精确修订审批及相应实现验证；待决事实不因设计登记而消失。实际业务代码、数据库 Schema、现有批准 Design/ADR 历史及 EP-001 安全门禁不因本次修订改变。

## Package Document Map

Single-file layout; this entrypoint owns the complete architecture narrative.

## Revision Notes

- 2026-11-30 — Working revision 1: register the previously reviewed architecture guide; preserve the historical experiment and existing security gates.
