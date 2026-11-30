# DataFox Observability Control Plane — 架构设计输入

状态：Proposal（待评审）；修订日期：2026-11-30。
代码基线：`main@19784c2c74c9a49d8e5c5655d9db425d2cf5f432`（PR #28 已合入 RepoHarnessKit v0.15.5）。
前一版：[`41efcd8`](https://github.com/XiaoWeiKIN/apm-control-plane/blob/41efcd8bf1251808ff3a370d37a686c69b72e4a0/docs/architecture/observability-control-plane-proposal.md)。

本文供维护者和实现者评审目标架构、状态归属、信任边界及实施顺序。它不是已发布的 Design、已接受的 ADR 或已激活的 ExecPlan，不改变 DD-001、ADR-001、EP-001 的权威状态。除明确引用的现有代码和历史实验外，正文均为候选设计，不代表已实现。

## 1. 产品范围

Control Plane 管理可观测系统自身及监控接入的生命周期，首批对象为现有 Java Agent、vmagent、VictoriaMetrics 集群，以及用于主机和中间件监控服务发现的 Consul。后续可接入 OTel Collector、ClickHouse、vmalert 等可观测组件。

主机、MySQL、Redis 等业务资源是被观测对象；Control Plane 负责其监控接入关系，不接管它们的业务运行生命周期。

非目标：通用 CMDB、云管平台、业务中间件运维、替代 Consul SD 或 Kubernetes Operator、自建遥测数据通道、通用工作流 DSL。

核心约束：已有采集、服务发现、遥测处理和写入路径不依赖 Control Plane 在线。控制服务中断可以暂停新的管理变更，但不能中断已有数据面；该要求须通过真实故障测试验证。

### 1.1 相对上一版的架构变化

| 上一版 | 本次建议 | 原因 |
| --- | --- | --- |
| Fleet、Discovery、Collection、Configuration、Health、Operation 六个平级领域 | Agent、Collection、Infrastructure 三个业务领域 | 让同一业务的策略、配置、状态及故障处理由同一个责任方协调 |
| Fleet 作为统一资源所有者的候选方案 | Fleet 为授权后的跨领域查询视图 | 防止重复 Inventory、身份和 Desired 状态 |
| 所有 Component 默认依附 Cluster | 根据组件真实部署形态选择身份，Cluster 非必选 | 独立 vmagent、单机 VictoriaMetrics 和 Agent 不必伪造集群 |
| 单 Org 授权连接作为初始假设 | 明确 Platform Scope 与 Org Scope；首期仍限单 Org 只读 | 避免共享基础设施被多个 Org 重复管理或越权操作 |
| 通用配置发布与任务能力 | 保留 Agent 专用发布语义，第二个真实实现出现后再提取共性 | 避免把 OpAMP Hash ACK、GitOps 和 Operator 收敛混成同一状态机 |
| readiness 探测作为首个 Fleet 切片 | readiness 是集成技术验证；MVP 必须形成 Consul 与 vmagent 的业务核对闭环 | 可达性不能证明监控接入或数据写入正常 |

## 2. 现有代码事实与演进边界

- [Agent Inventory 与数据库](../../internal/storage/gormrepo/store.go#L30-L49)：以 (org_id, instance_uid) 标识 OpAMP Agent，使用 storekit，迁移由 datafox-schema 管理。
- [发布事务](../../internal/storage/gormrepo/releases.go#L169-L210)：Java Sampling、ConfigMap 及 OpAMP Capability 专用校验；事务冻结目标、保存 Desired 和审计。
- [配置版本](../../internal/storage/gormrepo/config_revisions.go#L18-L39) 保存不可变 OpAMP ConfigMap。 [配置协调](../../internal/storage/gormrepo/reconcile.go#L27-L39) 与 [兼容性判断](../../internal/storage/gormrepo/reconcile.go#L146-L155) 同样面向 Agent 语义。
- [HTTP 路由装配](../../cmd/server/main.go#L647-L657) 保留既有 Agent/OpAMP API；[身份认证](../../internal/auth/auth.go#L11-L42) 的 Principal 当前只有 OrgID 和 CredentialID。
- [ADR-001](../adr/adr-001_agent-principal-uid-ownership.md) 为 proposed；[EP-001](../exec-plans/active/ep-001_build-control-plane/EXECPLAN.md) 仍保留 BLK-002 与未签收里程碑。既有代码和测试证据不等于生产验收。

当前实现以 Agent 管理为中心，且 OpAMP 交互、配置和数据库事务尚未完全解耦。设计不要求先搬迁代码，也不将 Agent 的发布记录泛化为基础设施操作记录。现有 Agent API、协议字节与 Hash、UID 归属、事务、CAS、回执语义和审计均保持兼容。旧 README、ARCHITECTURE 和详细合同保留其历史或现有适用范围；后续正式 Design 必须明确哪些事实需要更新，不改写批准快照。

## 3. 候选架构与模块职责

```mermaid
flowchart TB
    API["DataFox Admin API / Console"]
    F["Fleet: authorized read view"]
    A["Agent Management"]
    C["Collection Management"]
    I["Infrastructure Management"]
    S["Shared: Auth / Connection / Storage / Audit"]
    OP["OpAMP integration"]
    SD["Consul integration"]
    VM["VictoriaMetrics integration"]
    DEP["Deployment integration"]
    API --> A & C & I & F
    F --> A & C & I
    C -->|"Read authorized collector identity"| I
    A & C & I --> S
    A --> OP
    C --> SD & VM
    I --> SD & VM & DEP
```

上图仅描述目标协作关系，不是当前 Go import 关系。API 负责鉴权和请求路由；Agent、Collection、Infrastructure 分别负责完整业务用例。Fleet 读取各领域已经授权的资源视图，不拥有业务写入状态。Collection 可以读取 Infrastructure 提供的采集组件身份和状态，但不能控制其部署字段。共享能力与原生集成供各领域直接使用，不反向依赖业务领域，也不在共享层判断组件策略。

| 领域 | 拥有的决策和状态 | 明确不负责 |
| --- | --- | --- |
| Agent | Agent 注册、UID 归属、Session、采样策略、ConfigRevision、Release/Assignment、OpAMP ACK、配置回滚 | Consul 注册、vmagent 采集配置、VMCluster 扩容 |
| Collection | 被观测资源引用、预期端点、Scrape Job、发现源、注册映射、采集配置及策略、覆盖率和采集诊断 | 采集组件的部署与副本、业务主机和中间件生命周期 |
| Infrastructure | 可观测组件的部署身份、实例观测、集群拓扑、容量与运行健康、受控生命周期操作 | 租户采样策略、采集端点注册语义、业务采集配置 |
| Fleet（读视图） | 将各领域授权后的查询结果组合为组件清单 | 创建另一份 Agent/组件权威状态、写 Desired 或执行操作 |

vmagent 的副本、分片和部署状态归 Infrastructure；Scrape Job、采集周期、Relabel、目标筛选及 Remote Write 的业务配置归 Collection。Consul 的节点和集群运行状态归 Infrastructure，服务注册与目标发现关系归 Collection。涉及同一底层 Kubernetes 对象的字段可能跨域，写入者仍须按字段所有权和实际部署系统约束执行（见第 6 节），不能根据模块名称推断写权限。

共享 Auth、Connection、Storage、Audit 只封装真实共性。任务持久化机制在存在长周期操作后引入；健康判断、配置编译、策略解析和运维动作留在拥有相应业务语义的领域内。集成客户端负责协议、版本、超时、分页和错误映射，不决定监控覆盖率、Org 授权或扩容策略。首期不创建统一 Provider、ResourceController、ReleaseEngine 或任意命令/URL 执行接口。

## 4. 领域身份、作用域与权威来源

### 4.1 平台和组织边界

Org 仍为现有平台的组织级租户与授权边界，复用可信数值 `org_id`（Go int64 / SQL BIGINT），不新建组织主数据。

| 作用域 | 资源示例 | 候选权限边界 |
| --- | --- | --- |
| Platform Scope | 多 Org 共享的 VMCluster、Consul、vmagent 工作负载 | 明确的平台运维角色和资源授权；读取全局拓扑与变更须分别授权 |
| Org Scope | Agent、被观测资源、采集策略、授权 Target | 来自平台 IAM 的可信 Org 与资源/动作授权 |
| 共享资源关联 | Org 可使用的平台集群、采集组或写入目的地 | 由平台显式分配或授权；使用权不赋予集群运维权 |

同一共享集群只维护一个权威部署身份，不能为每个 Org 复制成可独立执行扩容的资源。Org 用户只能看到自身被授权的监控接入与必要的组件关联，不能直接获取包含其他 Org 数据的原始 Catalog/Targets、地址、配置或凭证。平台管理员的跨 Org 查询和变更也需要独立授权及审计，不能用 `org_id=0`、空 Org、Agent 自报标签或 Consul metadata 作为隐式提权。

当前静态 Credential 认证不足以提供上述生产权限。首期允许受信运维配置中明确授权的单 Org、单一连接范围进行只读验证；如果无法证明外部响应全部处于该范围，则拒绝接入或仅在受控实验环境使用。共享资源授权与 IAM 方案仍待确认，不以此文替代 ADR-001 或解除 BLK-002。

### 4.2 逻辑资源身份

| 概念 | 权威身份及含义 |
| --- | --- |
| Connection | 经授权的访问路径及凭证引用；有稳定连接 ID，但连接地址或凭证不构成外部资源身份 |
| Managed Deployment | Infrastructure 识别的逻辑部署单元；由稳定部署系统标识和原生对象身份确定 |
| Managed Cluster | 仅在外部系统存在集群语义时使用，例如 VMCluster 或 Consul Cluster |
| Managed Component | 实际可管理的工作负载或组件组；在其权威部署范围内具有稳定原生 ID |
| Managed Instance | 组件的运行实例；如 Kubernetes Pod UID。实例重建可产生新身份，部署身份不必改变 |
| Agent Instance | 沿用 (org_id, instance_uid)；Agent 领域独占该身份 |
| Monitored Resource | Org + 资源真源 ID + 稳定外部资源 ID；仅保存监控接入所需引用 |
| Scrape Endpoint | Monitored Resource + 稳定 endpoint ID；地址/端口/路径可变化 |
| Scrape Job | Collection 所拥有的采集任务；有稳定 job ID 和生效配置版本 |
| Expected Target | 已授权的 Endpoint 与 Scrape Job 的关联；代表一个应执行的采集关系 |
| Registration | 外部注册作用域内的原生注册键；Consul 需包含实际适用的 partition、namespace、DC、node、service ID |
| Collection Group | 采集职责与 Infrastructure 管理的工作负载之间的引用；不重复定义组件身份 |

Deployment、Cluster、Component 是候选逻辑概念，不要求全量建表，也不要求所有资源形成固定三层树。单个可观测组件可以没有 Cluster；独立实例可以直接来自受信配置。Fleet 不改变 Agent ID。Connection 可以更换端点或凭证，也可能有多条路径到同一个外部资源；不得因路径变化自动创建第二个权威部署。

新增持久身份前必须确认外部来源可提供稳定 ID。不得以 IP、显示名称、连接会话或单一标签猜测全局身份；无法可靠关联的资源应显示为未知，不自动合并或触发变更。

### 4.3 状态归属

| 事实或意图 | 权威来源 / Control Plane 责任方 |
| --- | --- |
| 主机/中间件存在性 | 实际资源管理平台（待确认）；Collection 只同步必要引用 |
| 期望采集关系、采集策略 | 经授权的资源源及 Collection 规则 |
| Consul 实际注册 | Consul，区分原始写入者；Collection 管理授权注册映射 |
| 实际发现和采集 | vmagent；Collection 负责解释采集观测 |
| 实际写入和数据新鲜度 | VictoriaMetrics 查询与写入证据；Collection 负责端到端接入判断 |
| 部署、拓扑、副本及运行状态 | Kubernetes/实际部署系统和组件原生状态；Infrastructure 负责运维判断 |
| Agent 配置意图及回执 | Agent Assignment 与 OpAMP，维持现有事务和状态机 |
| 操作意图及审计 | 发起操作的业务领域；共用存储/审计机制可以保存记录，不拥有业务决策 |

跨领域读模型不能成为新的 Desired 真源。若保存观察快照，必须附来源、观测时间、是否完整及适用范围；同步失败不得覆盖最后一次成功快照的内容和时间。最后尝试时间、最新成功时间及错误原因分别记录，过期或失败不能自动解释为资源停止或消失。

## 5. Consul 与 vmagent 的纵向闭环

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

### 5.1 跨系统目标关联

例如 MySQL 实例的监控端点需要经过资源真源、Consul 注册、Scrape Job、vmagent relabel 及 Remote Write 后才能定位后端序列。一个端点可被多个 Job 采集；HA 多副本和分片也可能出现多份观测。

候选关联合同如下：

| 环节 | 关联依据 | 不可靠时的处理 |
| --- | --- | --- |
| 资源 → Endpoint | 资源真源的稳定 resource ID / endpoint ID | 未提供稳定身份则暂不建立自动管理映射 |
| Endpoint → Consul | 经核实的完整 Registration 键及 endpoint 映射 | 同地址或同 service name 不足以证明相同 |
| Consul → vmagent | 原始发现标签、Job、生效配置及必要的稳定标识映射 | Relabel 删除或改写标识导致歧义时标记 UNKNOWN/AMBIGUOUS |
| vmagent → VictoriaMetrics | 目标标识在 relabel/remote write 后仍可核实，并有可信的存储租户路由和查询证据 | 不具备映射契约时不宣称入库覆盖率 |

若拥有采集配置写权，可以评估保留稳定、低基数的资源/端点标签；是否引入标签、命名及保留策略须结合现有标签规范和数据规模验证，不能为了关联自动向全部时序增加高基数标签。对既有配置只能可靠关联时才归并；猜测结果不参与注销、自动修复或覆盖率成功计数。

### 5.2 独立状态维度与覆盖率

分别记录 expected、registered、discovered、active scrape、last scrape outcome、ingestion freshness。每项状态都有适用对象、观测来源、时间和完整性，不能用单一递进枚举覆盖不同事实。Ready、已注册、已发现、采集成功和已入库具有不同含义。

设 E 为同一 Org、选择范围和生效策略版本下的预期 Target 集合（Endpoint × Job，或经过明确约定的资源级统计口径）。每项覆盖率的分子只包含 E 内满足对应条件、观测新鲜且身份关联确定的去重 Target。注册覆盖率、发现覆盖率、采集成功覆盖率、入库覆盖率分别计算；HA 副本不会扩大分子或分母。若业务要求所有副本或分片健康，应单独提供该维度，不能混用至少一个副本成功的口径。

- E 不存在、为空、来源不完整或过期时，覆盖率不可计算（空集合与未知分别展示），不得报告 100%。
- E 有效时，若部分实际观测未知，显示已确认成功 / E 以及未知数量，并标记结果为部分证据；未知不计成功，也不伪装成确定失败。
- 无权威资源源时，MVP 只能提供已发现范围的采集状态核对，不宣称全量监控覆盖率。
- 存储数据验证需要可信租户路由、稳定标签及符合 Job 周期的数据新鲜度窗口。没有这些契约时，入库状态保持未知，不以 Remote Write 请求成功代替查询证据。

### 5.3 Consul 所有权与删除安全

首期只读核对，不假设 Control Plane 是已有 Consul 注册的写入者。Consul Agent 注册与 Catalog 注册不等价；必须使用实际注册所有者的 API 和一致性契约，不直接覆盖 Agent 维护的记录。

未来允许注册写入前，需有明确的注册 ownership、授权连接、稳定幂等注册键、可信删除事件或可证明完整的源快照、影响范围限制、执行后读回和审计。超时、分页中断、ACL 过滤、部分结果、未证实的空快照或关联歧义均不能推断目标已删除。仅对确认属于 Control Plane 管理的记录执行注销；外部所有记录默认只读。合法的全量删除也需要确认其来源、范围及安全限制，不能由一次空查询直接触发。

上游接口验证输入：
- [Consul Agent Service API](https://developer.hashicorp.com/consul/api-docs/agent/service)
- [Consul Catalog API](https://developer.hashicorp.com/consul/api-docs/catalog)
- [vmagent](https://docs.victoriametrics.com/victoriametrics/vmagent/)
- [VictoriaMetrics Operator VMAgent](https://docs.victoriametrics.com/operator/resources/vmagent/)

部署版本、实际可用 API、Consul ACL 可见范围及当前写入方仍待核实。Control Plane 不重写服务发现协议或 vmagent 分片算法。

## 6. 状态收敛、配置与运维操作

### 6.1 按真实执行方式组织

| 执行方式 | 实例 | 最小实现与失败边界 |
| --- | --- | --- |
| 持续协调 | Agent 配置、授权注册差异 | Agent 复用现有 Reconciler；新写入先持久化意图再执行外部 I/O，随后核对实际状态 |
| 只读/周期观测 | vmagent 状态、Consul 核对、容量趋势 | 受信连接 + 有界请求；先按需读取，证明轮询/批量需求后再增加调度和快照 |
| 有限操作 | 配置变更、扩容、升级 | 业务领域制定具体计划和验收；存在跨重启任务后引入持久状态及执行恢复 |

现有 Agent Release 不改为通用发布表。配置版本、下发、ACK 与业务生效具有独立语义；vmagent 的文件配置、Kubernetes CR 或 GitOps 不模拟 OpAMP ACK。第二种实际配置发布实现出现后，仅抽取经验证稳定的共性，例如审计、幂等键及任务执行机制。

### 6.2 单一写入责任

GitOps 为配置权威时通过其既有流程提交变更；Operator 管理 CR 时仅修改授权字段，不直接接管 Pod。HPA、Operator、GitOps 与 Control Plane 可能操作同一资源，必须按字段明确唯一权威写入方。例如采集策略与副本可能位于同一 CR，但两个领域不能提交相互覆盖的完整对象。使用部署系统支持的版本前置条件和字段级变更；写入权冲突或未知时拒绝，不建立控制循环互相覆盖。

### 6.3 有限操作的结果与恢复

第一个实际 Operation 优先选择可验证、低风险的 vmagent 配置变更或无状态组件扩容，具体由部署方式及写入权决定。候选状态：PENDING → VALIDATING → EXECUTING → VERIFYING → SUCCEEDED；前置不满足为 REJECTED，确认失败为 FAILED，外部请求结果无法确定为 UNKNOWN_OUTCOME。

同一操作意图携带目标身份、动作类型、预期绝对状态、资源版本、发起者及幂等键；相同目标上的冲突操作串行化。接受请求、外部提交成功与业务验收成功分别记录。对于副本变更使用期望副本数，不使用盲目累加。

外部超时或进程在请求后崩溃时，必须先读取当前对象及部署状态，才能判断是否已执行、是否可以继续或需要人工介入。若无法可靠读回或存在其他写入者，不得自动重复执行。即使副本数已经满足，也需要依组件特定合同验证就绪、写入/查询或采集质量；未验证不得标记 SUCCEEDED。对于跨重启执行器，持久意图、并发控制、执行所有权及恢复合同先于自动重试；具体实现由首个真实操作决定。

vmstorage 缩容、Consul Raft 成员变更等高风险操作排除出 MVP，不提供通用自动回滚。Control Plane 本身不可用时，Operator/GitOps 与已有数据面继续独立运行。

## 7. 连接、安全和部署边界

Connection 代表可信访问路径，不是任意 URL，也不是被管理资源身份。候选输入包含明确的资源作用域、连接 ID、外部系统类型、目标地址、权限范围与凭证引用。首期由受信运维配置提供，HTTP 用户不能直接传入待请求地址或凭证。先鉴权、查找授权资源，再发起对应组件的固定 API 请求；未经授权或配置非法时不产生外部请求。

生产连接须使用 TLS/ACL 与最小权限，限制出站网络及解析后的目标地址、防止 DNS/重定向绕过、限制请求时长/并发/响应大小、避免泄漏凭证和上游原始错误正文。私有地址可能是合法管理地址，不能使用简单的全局私网拒绝替代明确的出站授权。读权限与写权限分离。共享连接的外部 ACL 范围必须能够满足平台/Org 授权；不能将 ACL 过滤或无权访问解释为资源不存在。

目前优先采用能够验证的一种直连部署，不提前开发 Regional Connector。如果实际机房、VPC 或 Kubernetes 网络无法直达，再评估区域连接器的身份、传输和失败边界。连接拓扑变化不应迫使 Collection 重新实现 Consul 或 vmagent 的业务逻辑，但该扩展性尚未经实际迁移验证。

## 8. 存储、代码演进及公共机制

延用 storekit + GORM、PostgreSQL/MySQL 同合同、datafox-schema Admin domain Go DSL；迁移单执行者独立运行。不新增本地 Goose 迁移或运行时 AutoMigrate。当前 Agent 表、数值 Org ID 与复合引用约束保持不变。未来平台作用域与 Org 作用域的物理存储由 IAM/资源身份合同决定，不用虚假 Org ID、NULL 隐式授权或未经证实的复制表规避。

数据库只保存真实需要的持久管理意图、权威身份引用、必要观测快照与操作记录，不保存全部高频心跳、每次 scrape 状态或完整时序历史。Fleet 优先按需读取授权后的领域视图；不为统一展示提前建立第二份资产主表。只有数据规模和调用需求证明需要时再引入派生索引或缓存，并明确失效、来源和重建方式。

首个只读切片可在运维配置中声明一个授权的实例和连接，不必新增 SQL 表。跨资源源关联与注册持久化在稳定身份确认后再设计，迁移必须通过两种数据库的合同测试。

### 8.1 目标代码边界（候选，不是建包清单）

```text
cmd/server/                    现有装配与路由
internal/
  auth/                        现有认证；未来接入平台授权
  appconfig/                   现有受信配置
  config/                      现有 Agent 配置编译
  policy/                      现有 Agent 策略
  storage/gormrepo/            现有存储、事务和 Agent 发布协调
  collection/                  首期真实采集核对用例
  infrastructure/              有真实部署/运维用例时新增
  integration/
    victoriametrics/           原生 API Client
    consul/                    原生 API Client
    kubernetes/                确认部署方式和调用需求后新增
```

现有 Agent 领域可以跨当前包实现，暂不移动文件；仅当明确的耦合问题需要解决时作局部重构。Fleet 不要求独立 service 或持久表。Operation、Audit、Scheduler 等公共包等实际第二使用者或持久化需求出现后再判断。保持模块化单体，不提前引入消息队列、Temporal、Etcd、统一 Policy DSL 或复杂 Provider 框架。

## 9. 实施顺序与验收草案（非正式 ExecPlan）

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

### 9.1 变化与反例

以下为静态推演，不是已执行的变更实验。

| 场景 | 预计变化归属 | 不应受影响 / 验证 |
| --- | --- | --- |
| 新增 Redis 监控端点 | Collection 的资源接入和关联 | Agent 发布、Consul 集群运维不变；验收重复注册与稳定 ID |
| vmagent 从 VM 迁移到 Kubernetes | Infrastructure 的部署观察/执行，必要时更新 Collection Group 引用 | Scrape Job 和注册身份不因访问路径变化而重建；验证旧/新实例及目标关联 |
| Java Agent 新增采样策略 | Agent 策略、配置编译及既有发布合同 | Collection 与 Infrastructure 不理解新 Sampling JSON；复用 Agent 回归 |
| Consul 或资源源只返回部分数据 | Collection 的观测失败/完整性处理 | 无批量注销、无虚假覆盖率、数据面继续采集；故障注入 |
| 扩容 API 请求超时但外部已经提交 | Infrastructure 的具体操作核对与恢复 | 不重复增加副本，不误报成功；模拟响应丢失后实际状态读取 |

若上述变化需要所有领域同步理解同一 provider 语义，说明边界仍需调整。若实际部署是共享资源或无法获得稳定 Target ID，则相应生产功能受阻，不以额外通用层掩盖事实缺口。

## 10. 待决策及生产门禁

| 未知项 | 影响 | 临时约束 |
| --- | --- | --- |
| vmagent/VMCluster 运行在 K8s、VM 或混合部署 | 身份、分片、配置及扩容执行方式 | 首期只读；先验证一种实际部署 |
| 主机/中间件端点真源、稳定 ID 与标签规则 | 关联可靠性、覆盖率、删除 | 无权威源不报总体覆盖；关联歧义不触发变更 |
| Consul 版本、DC、namespace/partition、ACL、注册方 | 原生注册键、可见范围、唯一写入权 | 未明确前不写、不删、不接管 |
| 平台 IAM、共享集群与 Org 使用关系 | 资源授权、跨 Org 观测泄漏及重复执行 | 单 Org 受控只读；保留 BLK-002；未批准前不开放生产变更 |
| 网络拓扑、TLS、出站访问与凭证轮换 | SSRF、访问控制及故障隔离 | 仅允许已授权目标；不自研区域连接器 |
| 调用规模、观测频率、容量及 HA 目标 | 调度、缓存、并发、任务恢复 | 不预设吞吐/SLO、不宣称 HA；以实际需求决定 |

## 11. vmagent readiness 技术验证（历史证据）

上一版 B1 readiness 实验是本次候选 Integration Client 的技术输入，不是完整 Fleet/Collection MVP，也不构成正式验收证据。

### 11.1 上游源码

用户的 VictoriaMetrics 仓库在 [`master@2aecca1163c1c317c76b8733adc1223a558c9252` vmagent main.go](https://github.com/XiaoWeiKIN/VictoriaMetrics/blob/2aecca1163c1c317c76b8733adc1223a558c9252/app/vmagent/main.go) 中，`/ready` 在 PendingScrapeConfigs 大于零时返回 HTTP 425，否则返回 200 与 OK。Readiness 仅表示采集配置初始化，不证明 Target UP、Remote Write 正常或数据已入库。实际部署版本尚未确认。

[目标状态实现](https://github.com/XiaoWeiKIN/VictoriaMetrics/blob/2aecca1163c1c317c76b8733adc1223a558c9252/lib/promscrape/targetstatus.go) 的 WriteAPIV1Targets 返回 status、data.activeTargets 和 data.droppedTargets。全量目标拉取不混入高频 readiness 探测，具体 API 契约须按运行版本验证。

### 11.2 候选探测合同

受信实例连接校验与授权 → 有超时、禁止自动重定向的固定 GET /ready → 解析并返回观测。请求先通过 Org/资源授权，前置失败不发起外部请求。不返回上游错误正文或凭证。按需读取即可，不预设后台轮询、缓存或任务系统。

| 返回条件 | Readiness | Reason |
| --- | --- | --- |
| HTTP 200 且正文符合 OK 契约 | READY | 空 |
| HTTP 425（已核实上述源码版本） | NOT_READY | SCRAPE_INITIALIZING |
| 请求超时、网络错误 | UNKNOWN | REQUEST_FAILED |
| HTTP 200 但正文异常/过大 | UNKNOWN | INVALID_RESPONSE |
| 403、503、302 或其他未确认状态 | UNKNOWN | UNEXPECTED_HTTP_STATUS |

NOT_READY 不等于进程停止，UNKNOWN 不等于 NOT_READY。425 的解释需匹配真实部署版本，未知版本不猜测。若以后保存历史快照，失败不能覆盖最后成功观测。现有 Agent API 和 OpAMP 路径不变，新 API 由正式 Design 定稿。

### 11.3 独立本地实验及验证边界

上一轮在独立临时 Go module 中用标准库 net/http 和 httptest 实验上述状态分类。未接入仓库生产代码；没有调用真实 vmagent、Consul 或其他网络服务。

环境：Go 1.23.2 linux/amd64。实际运行 `GOTOOLCHAIN=local go test -race -v ./...`，测试输出 PASS（该独立 module）；随后单独运行 `GOTOOLCHAIN=local go vet ./...`，退出码 0。验证场景包括正常 200、425、403、503、伪装为 200 的登录页、超大响应、重定向拒绝、连接失败、请求超时、非法 URL。重定向目标在测试中不应收到请求。实验文件 SHA-256：
- go.mod: a9daa61de4a981f2251e0453cef487420f57a476b89f84e81958754640d9349a
- probe.go: c58927ae6793750647d545f7e0a4c1f8bffcb67200af125a813a2bc892cf7bd7
- probe_test.go: 89697f029b86327cd273a078020efc28fa2e72e641fc676a9e9c90378bb03454

这些是独立实验的执行记录，源码由上一轮交付附件提供；不是当前仓库 CI、不是仓库 Go 1.25 兼容性验证、不是正式验收证据。实验不包含真实 Org/IAM、持久化、凭证注入或部署发现。生产集成仍须完成上述合同与真实 vmagent 验证，另测跨 Org 拒绝且零外部请求、Control Plane 停止时采集继续，以及现有 APM 回归。

## 12. 工程治理与修订验证

主分支已通过 [PR #28](https://github.com/XiaoWeiKIN/apm-control-plane/pull/28) 升级 RepoHarnessKit v0.15.5，EngineeringSpecifications 保持 1.9.0，adaptive 治理模式不变。升级的 [CI 验证](https://github.com/XiaoWeiKIN/apm-control-plane/actions/runs/46433720777) 不代表本文修订或新增业务已通过验证。

本次修订依据上一版架构评审、实际 APM 源码以及 RepoHarnessKit v0.15.5 的 architecture-design / design-documentation 指导。适用的锁定规范包含 Semantic Naming、Data Boundaries、Implementation Simplicity、Technical Documentation 和 Derived Explanation Integrity。正式 Spec Router 激活、Design/ExecPlan 创建和运行时验证不由本文替代。没有手工分配 DD/EP 编号、修改生成索引或批准记录。

合入正式设计前，按[工程工作流](../PROJECT_WORKFLOW.md)完成 Spec 激活和审计、正式设计审批、实施计划及相应证据；本输入被正式制品采纳或替代后，不长期维护两份权威设计。实际业务代码、数据库 Schema、现有批准 Design/ADR 历史及 EP-001 安全门禁不因本次修订改变。
