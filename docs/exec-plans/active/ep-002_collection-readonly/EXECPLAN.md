---
schema_version: "2.8"
metadata_schema: "1"
artifact_type: exec-plan
id: EP-002
title: "Deliver read-only collection inspection"
status: blocked
latest_checkpoint:
research_refs: []
research_gate: not_required
research_gate_reason: "The first isolated read-only inspection uses existing upstream interfaces and the architecture proposal; production topology and mapping must be validated before implementation acceptance."
adr_refs: []
adr_constraint_refs: []
adr_evidence: []
design_refs: ["docs/design-docs/dd-002_observability-control-plane.md", "docs/design-docs/dd-001_opamp-control-plane.md"]
design_evidence: ["DD-001@rev:1@sha256:b379e90d2d7c98dc81b5f50e548c8e2c978533539d4dcd04a4e15028deea24b2"]
architecture_entrypoint: "docs/design-docs/dd-002_observability-control-plane.md"
architecture_decision_gate: not_required
architecture_decision_gate_reason: "No new durable decision is accepted by this plan; it depends on DD-002 approval and preserves DD-001 and EP-001 security gates."
architecture_compliance: applicable
architecture_compliance_reason: ""
required_benchmark_scenarios: []
verified_revision:
verification_evidence: []
archive_sha256:
created: 2026-11-30
updated: 2026-11-30
author: "AI assistant"
owner: "Unassigned"
---

# Deliver read-only collection inspection

This ExecPlan is a bounded living document. Keep current truth synchronized. Preserve historical events without rewriting them, and seal older events into immutable history checkpoints when the root working set grows.

## Purpose / Big Picture

运维人员能够在一个已授权的采集组中核对 Consul 注册与 vmagent 实际 Target，查看发现、丢弃、采集失败、未知/歧义状态及观测时间。首个切片只读，不执行注册、注销、Reload 或扩容；未接入权威资源源时不宣称总体覆盖率。

## Current Snapshot

- Latest checkpoint: none.
- Current milestone: M1 — 设计审批与真实只读接入合同。
- Current state: DD-002 工作修订 1 已由 designctl 标记 review_ready，未发布；未开始生产代码。DD-001 rev1 和 EP-001 BLK-002 保持原状。
- Next action: Design Owner 对 DD-002 精确修订明确审批；确认一种 vmagent/Consul 部署、版本、身份映射、可见范围与受信访问路径，再解除本 EP 的 BLK-001/002。隔离环境可以做非生产实验，但不能声称真实部署已验证。

## Context and Orientation

Telemetry Management 下的 Collection & Processing 拥有注册与采集关系核对，Infrastructure 拥有组件部署，Instrumentation 保留现有 Agent/OpAMP。现有代码位于 `cmd/server`、`internal/auth`、`internal/appconfig`、`internal/storage/gormrepo`；计划新增 `internal/collection`、`internal/integration/consul`、`internal/integration/victoriametrics`，不迁移既有 Agent 表或 API。详细模块合同见 DD-002 第 3、5、8 节。

## Constraints and References

| Source | Why it matters | When to read |
|---|---|---|
| `docs/design-docs/dd-002_observability-control-plane.md` | 候选领域、身份、授权、依赖及只读 MVP | 设计审批和每个实现切片前 |
| `docs/design-docs/dd-001_opamp-control-plane.md` | 已发布 Agent 合同 | 涉及现有路由、认证及存储时 |
| `docs/exec-plans/active/ep-001_build-control-plane/EXECPLAN.md` | BLK-002 生产身份门禁 | 接入真实环境前 |
| `.github/workflows/ci.yml` | 现有 Go CI 命令 | 提交验证前 |
| `docs/PROJECT_WORKFLOW.md` | RepoHarnessKit 与 Spec 激活 | 修改前 |

## Research and Architecture Inputs

- Research gate: `not_required`.
- Research references: [].
- Architecture decision gate: `not_required`.
- Architecture compliance: `applicable`.
- ADR references: [].
- ADR constraint references: [].
- ADR evidence: [].
- Design document references: ["docs/design-docs/dd-002_observability-control-plane.md", "docs/design-docs/dd-001_opamp-control-plane.md"].
- Approved Design revision evidence: ["DD-001@rev:1@sha256:b379e90d2d7c98dc81b5f50e548c8e2c978533539d4dcd04a4e15028deea24b2"].
- Architecture entrypoint: `docs/design-docs/dd-002_observability-control-plane.md`.

本切片使用已核实 vmagent 源码与 Consul 原生 API 作为读取机制的依据；先验证实际版本及真实部署，无需为架构登记制造 concluded Research。没有 accepted ADR，不由本计划授权新长期安全决定。DD-002 尚未发布，不填其 evidence pin；批准后使用官方工具记录证据并更新计划。

## Architecture Compliance Matrix

| ADR constraint or architecture input | Implementation or preservation | Verification |
|---|---|---|
| docs/design-docs/dd-002_observability-control-plane.md | 只读、受信连接、Target 身份确定性、部分状态与观测范围；不新增通用框架 | 真实 Consul+vmagent 合同、无越权外部请求、关联与故障测试 |
| docs/design-docs/dd-001_opamp-control-plane.md | 保留现有 Agent API、协议及事务语义 | Go CI、现有 Agent ACK/CAS/回滚回归 |

Every structured constraint from every referenced ADR must appear exactly once.
For a legacy ADR without structured constraints, restate its applicable decision
at document level. Design Docs are explanatory inputs and cannot override an ADR.

## Benchmark Gate Set

- Required Scenario IDs: [].

| Scenario | Development decision or milestone gated | Completion contract |
|---|---|---|
| — | No Benchmark Scenario gate declared for this EP. | — |

This set is declared before implementation. Do not replace one Scenario with
another after observing results; change the plan and record the reason first.

## Plan of Work

先完成设计审批和部署/权限合同。随后在两个原生客户端内封装固定读取 API、响应边界和有界请求；在 `internal/collection` 内关联注册与 Target，返回明确观测结果。最后经现有 `cmd/server` 装配和 `internal/auth`、`internal/appconfig` 受信输入接入只读管理接口。先确认真实接口字段、路径、超时、ACL 与标签，不猜测配置。初期无需 SQL 表、后台任务、Provider 或统一健康引擎。

## Milestones

### M1: 设计与实际连接合同

取得 DD-002 精确批准修订及 evidence pin，确认单 Org 只读连接、部署版本、Consul ACL 和可靠关联字段，明确对外响应的未知/不完整语义。未满足则停止生产实现。

### M2: 原生只读集成

实现两个实际客户端，固定允许的读取路径，处理授权、超时、响应上限、错误及不完整响应。在隔离环境使用真实 Consul 和 vmagent 验证；记录镜像版本和实际请求结果。

### M3: Collection 核对与 API

实现一个业务用例和经授权的 API，区分已注册未发现、Relabel 丢弃、有效采集、失败、未知及歧义；没有完整预期集合时不返回总体覆盖率。执行现有回归与真实组件端到端验证。

## Concrete Steps

1. 在仓库根目录读取 DD-002 与 DD-001，核对设计状态和本 EP Blockers。先解除适用门禁，未取得批准证据不进入生产实现。
2. 激活匹配的锁定 Go、数据边界、命名与简单性要求；预检具体源文件及测试文件后再改代码。
3. 在 `internal/integration/consul` 与 `internal/integration/victoriametrics` 添加必要读取能力与测试；生产连接仅由受信配置解析。
4. 在 `internal/collection` 实现关联与诊断；通过现有 `cmd/server` 装配，不添加写接口。实际 API 路径与外部字段在 M1 确认后写入合同。
5. 从仓库根目录运行 `go test -race ./...`、`go vet ./...`、`go test -tags=integration -run=NoMatchingTest ./...`，并按 `.github/workflows/ci.yml` 执行格式、模块清单检查。真实 Consul/vmagent 集成测试命令待 M2 确认环境与实现后记录，不虚构通过记录。任何验证失败保留未完成状态。

## Validation and Acceptance

- [ ] DD-002 发布修订 pin 已由官方工具验证，部署版本、连接范围、ACL 和关联契约已明确。
- [ ] 真实 Consul + vmagent 环境中，已注册/未发现、被过滤、采集失败、成功、歧义及超时均有可复现观察。
- [ ] 跨 Org/无权、非法连接输入触发零外部请求；无重定向越权，秘密不进入输出。
- [ ] 不完整或过期响应不伪装为不存在，不执行注册/注销，不误报覆盖率；HA 重复观测不重复计数。
- [ ] 停止 Control Plane 后已有采集和写入继续；通过实际数据面证据核对。
- [ ] Go CI、现有 Agent API/ACK/CAS/回滚回归及 Harness/Specs/Design/ExecPlan 校验通过；保存对应实际提交、命令和结果。

### Required Benchmark Scenario Gates

- No required Benchmark Scenario gates.

完成归档由 archive-ep 记录 verified_revision 和 verification_evidence，当前不得预填。

## Idempotence and Recovery

只读核对可安全重复；每个请求受超时、响应大小及并发约束。失败标记未知/部分证据，保留最近成功观测语义（若尚无持久快照则明确无历史）。不执行任何注册、配置或部署变更；首次切片无 Schema 迁移。若集成失败，移除未发布的新增路由和客户端即可回退，不改变现有 Agent 事务或数据面。

## Progress

- [x] (2026-11-30) 官方 designctl 已登记 DD-002 review_ready；epctl 已分配本计划编号。
- [ ] M1 设计批准及部署/连接/关联合同。
- [ ] M2 只读原生客户端及真实组件测试。
- [ ] M3 核对 API、端到端验收及回归。

## Surprises & Discoveries

本地 GitHub DNS 不可用，通过 [只读源码包工作流](https://github.com/XiaoWeiKIN/apm-control-plane/actions/runs/46445975101) 获取锁定 RepoHarnessKit v0.15.5 与设计分支源归档；本地 CLI 在归档工作副本中运行，未把临时 Git HEAD 当作远程验证提交。

## Decision Log

- 2026-11-30：首个交付限定为只读 Consul/vmagent 核对，不把 /ready 探测当作完整 MVP；不提前创建 SQL 表或通用任务框架。该计划不接受 ADR 或替代 DD-002 审批。

## Blockers

| ID | Status | Opened | Resolved | Missing capability | Impact | Unblock or resolution |
|---|---|---|---|---|---|---|
| BLK-001 | open | 2026-11-30 | | DD-002 精确修订批准及 evidence pin | 不进入生产实现/验收 | Design Owner 明确批准工作修订 1，官方 CLI 发布、验证并固定证据 |
| BLK-002 | open | 2026-11-30 | | 实际只读部署、Consul ACL/注册范围和稳定关联字段未核实 | 不开放生产连接或声称端到端可用 | 核实一种真实拓扑、信任边界、版本、身份及 ACL；若共享基础设施则先确认平台授权合同 |

## Outcomes & Retrospective

当前仅完成设计与计划登记，未实现或验收只读采集功能。完成 M1–M3 后在本节记录真实结果、差距及经验，再执行归档。

### Knowledge promotion candidates

- None.

## Interfaces and Dependencies

Go 1.25、现有 net/http、auth/appconfig；优先标准库或实际需要的成熟 Consul SDK。外部客户端只读取固定 API，业务用例返回已授权、带观测范围和时间的关联结果。现有 OpAMP/GORM/storekit/datafox-schema 保持兼容；本切片不添加写操作或 Schema。具体签名和新 HTTP 路径在 M1 确定。

## Artifacts and Notes

- Plan: `docs/exec-plans/active/ep-002_collection-readonly/EXECPLAN.md`
- Full logs, traces, screenshots and generated evidence belong under `artifacts/`; keep only concise observations and paths here.

## Revision Notes

- 2026-11-30T15:07:43Z — Initial plan created.
