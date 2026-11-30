# DataFox Observability Control Plane — 架构设计输入

状态：Proposal（待评审）；日期：2026-11-30。
基线：main @ ef89b8ee3bb728825fffbb032449bdee55cdbc80。
本文记录已讨论的产品范围、候选设计与后续验收条件，不是已发布的 Design、已接受的 ADR 或已激活的 ExecPlan，不改变 DD-001、EP-001 或 ADR-001 的权威状态。

## 1. 产品范围

目标：统一管理可观测系统的组件生命周期、监控接入及自动化运维。
首批真实场景：现有 Java Agent，VictoriaMetrics/vmagent，以及用于监控服务发现的 Consul。
后续可接入 OTel Collector、ClickHouse、vmalert 等可观测组件。业务主机、MySQL、Redis 等是被观测资源，而非由本系统接管业务运维的对象。

非目标：通用 CMDB、云管平台、业务中间件运维、替代 Consul SD 或 Kubernetes Operator、自建遥测数据通道、通用工作流 DSL。
Control Plane 停止运行时，已有采集及遥测上报不应依赖其在线服务；这一要求须通过故障测试验证。

## 2. 现有代码事实与演进边界

- [Agent Inventory 与数据库](../../internal/storage/gormrepo/store.go)：以 (org_id, instance_uid) 标识 OpAMP Agent，数据库连接复用 storekit，迁移由 datafox-schema 管理。
- [发布事务](../../internal/storage/gormrepo/releases.go)：Java Sampling/OpAMP Capability 专用校验，冻结目标并原子写入 Desired 与审计事件。
- [配置协调](../../internal/storage/gormrepo/reconcile.go)：配置 Hash、Generation、RowVersion 和 ACK 对账。
- [批次发布](../../cmd/server/rollouts.go)：现有 Agent UID 批次发布、继续和补偿回滚入口。
- [身份认证](../../internal/auth/auth.go)：静态 Credential 映射；生产身份、撤销、权限和 HA 尚不能视为完成。
- [EP-001](../exec-plans/active/ep-001_build-control-plane/EXECPLAN.md) 保留 BLK-002 及未正式签收的里程碑。现有 P1–P3.3 合并事实不代表生产验收通过。
- [README](../../README.md) 与早期 [ARCHITECTURE](../../ARCHITECTURE.md) 的实现状态描述存在时间差。本提案依据代码基线，不改写历史文档的证据或审批状态。

保留现有 Agent API、OpAMP 消息、配置字节/Hash、数据库事务和审计语义。暂不重命名仓库或 Go module，不迁移现有 Agent 表，不将 vmagent/Consul 伪装成 OpAMP Agent。

## 3. 候选架构与模块职责

```mermaid
flowchart TB
    API["DataFox Console / Management API"]
    F["Fleet"]
    D["Discovery"]
    C["Collection"]
    CFG["Configuration"]
    H["Health"]
    O["Operation"]
    S["Org / IAM / Storage / Audit"]
    API --> F & D & C & CFG & H & O
    F & D & C & CFG & H & O --> S
    F --> VM["VictoriaMetrics / Kubernetes"]
    D --> CONSUL["Consul API"]
    C --> VMA["vmagent API"]
    CFG --> AG["Existing OpAMP Gateway"]
    H --> VM & CONSUL & VMA
    O --> VM
    CONSUL -. discovery .-> VMA
    VMA == remote write ==> VM
```

此图为候选职责图，不是当前代码依赖或已部署拓扑。实际采集路径不经过 Control Plane。模块是业务边界，不是六个微服务；首期只在存在实际调用时新增包和接口。

| 领域 | 状态所有权 | 首期范围 |
| --- | --- | --- |
| Fleet | 可观测组件身份、位置和最新观测 | vmagent/Consul/VMCluster 只读 Inventory；Agent 由现有 Inventory 提供 |
| Discovery | 发现源、注册映射、注册所有权 | Consul Catalog 只读核对；写入另设门禁 |
| Collection | 预期 Target、采集关联和覆盖率 | 资源—端点—实际 Target 核对 |
| Configuration | 策略、配置版本、发布意图 | 保留现有 Agent 实现；第二种实际发布需求出现后提取共性 |
| Health | 带证据和新鲜度的异常发现 | 发现、采集和写入诊断 |
| Operation | 持久运维意图、执行状态和审计 | 在安全契约明确后实现一种受控操作 |

共享 Org、认证授权、存储及审计机制，不强制统一所有状态机、策略语言、配置序列化或执行协议。外部集成使用明确的组件专用客户端，禁止万能 Execute(command) 或任意 URL 代理。

## 4. 领域身份与权威来源

Org 继续使用现有平台数值 org_id（int64 / BIGINT），不新建组织主数据。共享基础设施不等同于某个业务租户；首期只接入明确授权且归属单 Org 的连接，共享集群授权模型待设计，禁止根据 Agent、Consul tag 或资源自报 Org 授权。

| 概念 | 含义 | 候选稳定身份 |
| --- | --- | --- |
| Connection | 授权访问的外部系统 | Org + connection ID；地址不是身份 |
| Managed Cluster | 可观测组件的逻辑集群 | Org + 已授权连接 + 外部集群 ID |
| Managed Component | 可管理的实例组/工作负载 | 集群 + kind + 外部资源 ID |
| Managed Instance | 实际运行实例 | Component + 原生实例 ID，如 Kubernetes UID |
| Monitored Resource | 被观测主机/中间件 | Org + source ID + external resource ID |
| Scrape Target | 期望采集端点 | Resource + source 提供的稳定 endpoint ID |
| Registration | Consul 外部注册映射 | Connection + 实际适用的 partition/namespace/DC/node/service ID |
| Collection Group | 承担采集职责的 vmagent 组 | Fleet Component 引用；不重复维护实例身份 |

这些是逻辑实体，不是物理建表清单。先验证真实来源能否提供稳定 ID，禁止用 IP、显示名称、标签或易变会话作为全局身份。端点地址可以变化；同一个地址可能对应多个不同采集任务。Target 与 scrape job 可以多对多，运行实例与 Target 关系以实际观测为准，不另写 vmagent 分片算法。

| 事实 | 权威来源 |
| --- | --- |
| 主机/中间件存在性 | 实际资源管理平台（待确认） |
| 应采集端点 | 经过授权的资源源与采集接入规则 |
| 实际注册 | Consul；按原始注册管理方区分所有权 |
| 实际发现和采集 | vmagent |
| 实际写入与数据新鲜度 | VictoriaMetrics 查询及写入证据 |
| 部署与副本状态 | Kubernetes 或实际部署系统 |
| OpAMP Agent 配置状态 | Agent 回执 + 现有 Assignment |
| 管理操作意图和审计 | Control Plane |

## 5. Consul 与 vmagent 的纵向闭环

典型路径（待实际拓扑确认）：资源平台提供监控端点 → Control Plane 核对预期端点与 Consul 注册 → vmagent 直接通过 Consul SD 发现并采集 → Remote Write 到 VictoriaMetrics → Control Plane 验证状态。

首期从只读核对开始，不假设 Control Plane 是已有注册的写入者。需要明确区分 Consul Agent 注册与 Catalog 注册，分别按所属管理方操作；禁止直接覆盖由 Agent 维护的注册。上游接口参考：
- https://developer.hashicorp.com/consul/api-docs/agent/service
- https://developer.hashicorp.com/consul/api-docs/catalog
- https://docs.victoriametrics.com/victoriametrics/vmagent/
- https://docs.victoriametrics.com/operator/resources/vmagent/

这些链接是后续集成验证输入；本文未确认实际部署版本与 API 兼容性。

采集状态使用独立维度而非一个递进枚举：expected、registered、discovered、active scrape、last scrape outcome、ingestion freshness。每个观测包含来源、观测时间与有效性；未知、过期、失败和确认不存在有不同语义。注册成功不代表采集成功，采集成功不代表后端数据新鲜。

覆盖率的分母来自权威预期资源/端点集合，不来自当前 Consul 或 vmagent Targets；只有拿到完整且新鲜的分母才计算覆盖率。首期分别统计注册与采集覆盖，数据入库覆盖待稳定标签和可查询证据明确后新增。未知目标单独展示，不计作已验证成功。未配置预期资源源时只报告已发现目标，不宣称整体覆盖率。

未来注册写入要求：显式 ownership、幂等 ID、授权连接、完整快照或可信删除事件、删除影响范围检查、执行后读回验证及审计。源超时、分页中断、ACL 过滤、部分结果或空快照不能推断全部资源已删除。只允许注销经确认由本控制平面管理的记录；外部管理记录只读。未确定 ownership 前不开放写接口。

## 6. 状态收敛与运维操作

区分三个执行方式：

- 持续协调：期望注册或配置与实际状态的差异。Desired 在事务中提交后才执行外部 I/O；外部事实读回后更新 Observed。
- 周期观测：定期巡检或容量预测。先校验连接及授权，限制请求时长与并发，失败保留最近成功快照并标记过期。
- 有限操作：扩容、升级、配置变更。持久化操作意图、前置检查、执行、验证、终态与审计。不要把每个操作做成无限重试的 Controller。

现有 Release 保留其配置发布语义。未来 Operation 与 Release 可以关联，但不将所有运维操作强行放入 Agent Assignment。首个真实运维操作优先选择低风险、可验证的 vmagent 配置或无状态组件扩容，具体由部署方式决定。若 GitOps 是配置权威，变更通过其既有流程提交；若 Operator 管理 CR，则只修改授权的 CR 字段，不直接接管 Pod。

操作状态必须区分已提交、已执行和已验证。外部写入超时后先读回状态，不能无条件重复执行。涉及 vmstorage 缩容、Consul Raft 变更等高风险操作不纳入 MVP，也不承诺通用回滚。

## 7. 存储和代码演进

继续使用 storekit + GORM、PostgreSQL/MySQL 同合同、datafox-schema Admin domain Go DSL；禁止新增本地 Goose 迁移或运行时 AutoMigrate。迁移由单执行者独立运行。新实体采用可信 org_id 与复合引用约束，保留旧 Agent 表和 API。

候选最小存储增量：授权连接引用、可观测组件最新快照（按真实发现源设计）。Collection 与 Registration 表在端点权威来源和身份确认后新增。不把全部高频心跳、每次 scrape 状态或时序历史写入 SQL；大规模趋势复用监控存储。读模型不能变成另一份 Agent Desired 权威。

首期 Go 包按实际功能增加 fleet、integration/victoriametrics、integration/consul 等必要边界，具体命名以正式设计与现有代码为准。现有 server / gormrepo / auth / policy / config 不为目录对称而搬迁。默认仍为模块化单体，不提前引入 Temporal、Kafka、Etcd、通用 Provider 框架或统一策略 DSL。

## 8. 实施顺序与验收草案（非正式 ExecPlan）

| 增量 | 实际交付 | 必要验收 / 停止条件 |
| --- | --- | --- |
| A：治理与范围 | 正式 Design/ExecPlan、明确部署方式和权威来源 | 用 pinned RepoFoundry CLI 创建和验证；保留既有安全门禁；未决项不得当作批准 |
| B：只读 Fleet | 接入一种真实 vmagent 部署；查询实例、身份、版本与可达性 | 真实实例发现、重启、重复同步、超时、跨 Org 拒绝；Agent 原有 API/ACK 回归；涉及 Schema 时双方言合同 |
| C：Discovery/Collection | 一种真实资源源 + Consul + vmagent 只读关联 | 完整与部分列表、未注册、已注册但未发现、采集失败、状态过期、重复端点、未知分母 |
| D：健康诊断 | 采集异常、写入积压、数据新鲜度证据 | 使用真实数据面故障验证；不可达不被误判为进程停止 |
| E：受控写入 | 一种明确 ownership 的注册变更或配置发布 | 权限、幂等、冲突、重启恢复、执行后验证、审计、无越权写入；须先解除适用安全阻塞 |
| F：自动化运维 | 一个有安全边界的容量或运维操作 | 前置检查、单写入责任、并发限制、外部未知结果读回、失败停止及实际服务验证 |

不要求一次交付全部增量。B 的首个切片完成并获得证据后再提取共用接口；C 的资源源和部署方式没有确认前，不猜测连接器与注册方式。任何增量不得因 Control Plane 故障中断已有采集路径。

## 9. 待决策及生产门禁

| 未知项 | 影响 | 临时约束 |
| --- | --- | --- |
| vmagent/VMCluster 部署在 K8s、VM 或混合 | 发现身份、配置和扩容执行方式 | 首期只读；先确认一种真实部署 |
| 主机/中间件端点真源与 ID | 预期覆盖率、删除语义 | 不凭 Consul 反推出全量预期资源 |
| Consul 版本、DC、ACL、注册责任方 | 读写 API、授权与数据完整性 | 未明确前不写、不删、不接管 |
| 连接网络与凭证生命周期 | SSRF、越权、跨机房访问 | 仅受信运维配置的授权目标；凭证引用不入日志；TLS 和最小权限 |
| 平台 IAM、共享组件归属 | 数据和操作隔离 | 保留 EP-001 BLK-002；未批准前不开放生产变更 |
| 规模、轮询频率与 HA 目标 | 并发、持久化、任务租约 | 不预设吞吐/SLO，不宣称 HA；用测量决定扩展 |

## 10. 工程治理与验证状态

本文件是供后续正式 Design 使用的待评审输入。仓库要求 RepoFoundryAI v0.15.1 / EngineeringSpecifications v1.9.0。当前编辑环境不能运行 RepoFoundry/designctl/epctl、Spec Router 或 Go 测试，专业 Skill 的 controlled-writing 指南也未能在该环境执行或读取。已读取仓库治理说明与相关锁定规范；未生成正式激活 receipt，未分配 DD/EP ID，未手改生成索引，未声明任何测试通过或决策获批。

合并或实施正式设计前，使用仓库 [工程工作流](../PROJECT_WORKFLOW.md) 激活适用规范、建立正式 Design 和 ExecPlan、运行对应验证及审计，并由有权人员确认必要设计和安全决策。后续正式制品应引用或替代本输入，避免长期维护两份权威设计。


## 11. Fleet MVP：首个只读 vmagent 切片

2026-11-30 进一步验证：将第一阶段拆为两个独立切片。B1 使用运维侧预配置的单 Org、单实例连接，完成只读状态探测；B2 在确认真实部署方式后接入 Kubernetes 或其他发现源。B1 不宣称实现自动发现，也不新增写入操作。这样可以先验证状态语义，而不提前决定 K8s/VM 的统一资源框架。

### 11.1 上游证据

用户的 VictoriaMetrics 仓库在 `master@2aecca1163c1c317c76b8733adc1223a558c9252` 的 [vmagent main.go](https://github.com/XiaoWeiKIN/VictoriaMetrics/blob/2aecca1163c1c317c76b8733adc1223a558c9252/app/vmagent/main.go) 中，`/ready` 在 PendingScrapeConfigs 大于零时返回 HTTP 425，否则返回 200 与 OK。该源码说明 readiness 仅代表采集配置初始化，不证明所有 Target UP、Remote Write 正常或数据已经入库。用户实际运行的版本尚未确认。

[目标状态实现](https://github.com/XiaoWeiKIN/VictoriaMetrics/blob/2aecca1163c1c317c76b8733adc1223a558c9252/lib/promscrape/targetstatus.go) 的 WriteAPIV1Targets 返回 status、data.activeTargets 和 data.droppedTargets。官方 [vmagent 文档](https://docs.victoriametrics.com/victoriametrics/vmagent/#monitoring) 同时说明 /metrics、/ready 与 /api/v1/targets 的用途。B1 只使用 /ready，不将 Target 全量拉取混入高频 readiness 探测。

### 11.2 B1 候选实现合同

- 输入：受信运维配置中的 org_id、稳定实例 ID、授权管理地址、超时及凭证引用。HTTP 请求者不能提交任意探测 URL；不从目标响应推导 Org 或实例身份。首期一个配置项必须对应一个实例，不允许用负载均衡地址冒充实例身份。
- 输出：实例身份、最新 readiness 观测、观测时间与受控 reason code。使用与进程健康、采集质量、写入状态不同的字段。
- 顺序：验证 Org 与连接权限 → 解析受信连接 → 发起有超时的固定 GET /ready → 根据已确认协议解析响应 → 返回最新观测。前置失败不发起外部请求。禁止自动跟随重定向，不输出上游错误正文或凭证。生产实现需复用 HTTP client、配置 TLS/ACL、限制并发与出站访问；这些约束尚未实现。
- B1 可以先使用按需查询，不预设后台轮询、缓存表或任务系统。需要最新快照持久化或批量访问时，根据真实调用需求引入。若后续保存历史快照，观测失败不能覆盖最后成功观测的时间与内容，必须同时记录最近探测失败。
- 现有 /api/v1/agents 与 OpAMP 路径保持不变；新 API 路径和配置结构由正式 Design 定稿，不在此次实验中发布。

| 返回条件 | Readiness | Reason |
| --- | --- | --- |
| HTTP 200 且正文符合 OK 契约 | READY | 空 |
| HTTP 425（该源码版本） | NOT_READY | SCRAPE_INITIALIZING |
| 请求超时、网络错误 | UNKNOWN | REQUEST_FAILED |
| HTTP 200 但正文异常/过大 | UNKNOWN | INVALID_RESPONSE |
| 403、503、302 或其他未确认状态 | UNKNOWN | UNEXPECTED_HTTP_STATUS |

NOT_READY 不等于进程停止；UNKNOWN 不等于 NotReady。HTTP 425 的解释必须与部署版本的实测证据匹配，其他版本语义未核对前不猜测。

### 11.3 独立本地实验及验证边界

本轮在独立临时 Go module 中用标准库 net/http 和 httptest 实验上述状态分类。未接入仓库生产代码；没有调用真实 vmagent、Consul 或其他网络服务。

环境：Go 1.23.2 linux/amd64。实际运行 `GOTOOLCHAIN=local go test -race -v ./...`，测试输出 PASS（该独立 module）；随后单独运行 `GOTOOLCHAIN=local go vet ./...`，退出码 0。验证场景包括正常 200、425、403、503、伪装为 200 的登录页、超大响应、重定向拒绝、连接失败、请求超时、非法 URL。重定向目标在测试中不应收到请求。实验文件 SHA-256：
- go.mod: a9daa61de4a981f2251e0453cef487420f57a476b89f84e81958754640d9349a
- probe.go: c58927ae6793750647d545f7e0a4c1f8bffcb67200af125a813a2bc892cf7bd7
- probe_test.go: 89697f029b86327cd273a078020efc28fa2e72e641fc676a9e9c90378bb03454

这些是独立实验的执行记录，源码由本轮交付附件提供；不是当前仓库 CI、不是仓库 Go 1.25 兼容性验证、不是正式验收证据。实验不包含真实 Org/IAM、持久化、凭证注入或部署发现。B1 集成仍须完成上述合同与真实 vmagent 验证，另测跨 Org 拒绝且零外部请求、Control Plane 停止时采集继续，以及现有 APM 回归。

### 11.4 治理进展

已确认原 RepoFoundryAI 仓库现名为 [RepoHarnessKit](https://github.com/XiaoWeiKIN/RepoHarnessKit)，仍存在锁定 tag v0.15.1；已读取该版本 engineering-design、engineering-execution-plan 的 Skill 及 design controlled-writing 指南。当前本地环境没有 repofoundry，且 GitHub DNS 不通，无法直接安装或克隆仓库；GitHub Connector 仅支持读取与提交等操作，不能执行治理 CLI。仍不手工分配 DD/EP 编号或修改正式审批、生成索引与封存证据。正式 Spec 激活与 Design/ExecPlan 验证仍是生产集成门禁。
