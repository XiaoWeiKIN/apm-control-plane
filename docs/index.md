# Project documentation

This is the index for the apm-control-plane codebase. Product capability and implementation state must be distinguished from proposed architecture.

## Start here

- [README](../README.md) — 启动 Org-scoped Control Plane 和测试 Agent。
- [**P1–P3 技术选型（待评审）**](architecture/technology-selection.md) — 技术栈与 Go 1.25 兼容性矩阵。
- [**核心模块与职责边界（P1.1–P3）**](architecture/modules.md) — 六个功能模块、三个支撑模块、状态所有权、模块依赖与 P2 实施顺序。
- [**Control Plane 数据模型与 Schema 设计（待评审）**](architecture/storage-schema.md) — P1.1 已实现表、P2/P3 目标表、主外键、索引、事务与迁移路线.
- [**P1.1 Durable Agent Inventory（开发和部署指南）**](architecture/p1-durable-inventory.md) — storekit / DataFox Schema、PostgreSQL/MySQL、身份绑定、运行和验收。
- [**APM Control Plane：开发者架构指南（中文）**](architecture/README.md) — complete developer-oriented architecture, lifecycle, state, protocol contracts, extension model and implementation map.
- [ARCHITECTURE](../ARCHITECTURE.md) — source-backed P0 boundaries and proposed P1–P3 dependencies.
- [Functional requirements](requirements/APM_CONTROL_PLANE.md) — FR-001 to FR-013 and testable acceptance.
- [Engineering workflow](PROJECT_WORKFLOW.md) — RepoHarnessKit v0.15.5 / EngineeringSpecifications v1.9.0.

## Source-backed engineering research

- [R-001 — Gitea / Grafana / Casdoor / Collector 架构对比](research/active/r-001_opamp-oss-architecture/RESEARCH.md) — 固定提交的源码证据、反证与技术选型 Synthesis，未归档结论。

## Governed engineering artifacts

- [DD-001 OpAMP Control Plane (current, rev1)](design-docs/dd-001_opamp-control-plane.md) — existing approved Agent design; production security acceptance remains separate.
- [DD-002 DataFox Observability Control Plane (review_ready)](design-docs/dd-002_observability-control-plane.md) — two domains, three subsystems, module and development contracts; not approved.
- [EP-002 Deliver read-only collection inspection (blocked)](exec-plans/active/ep-002_collection-readonly/EXECPLAN.md) — first Consul + vmagent read-only slice; pending design approval and deployment contract.
- [EP-001 Deliver durable Control Plane (blocked)](exec-plans/active/ep-001_build-control-plane/EXECPLAN.md) — P1–P3 milestones, verification, identity decisions and blockers.
- [Design index](DESIGN-DOCS.md), [architecture decisions](DECISIONS.md), [execution plans](PLANS.md), [Research](RESEARCH.md), [Bugfixes](BUGFIXES.md), and [technical debt](exec-plans/tech-debt-tracker.md).

## Engineering controls

- [Locked Engineering Specifications](agent-guides/managed/index.md) and [Spec lock](.engineering/specs.lock.json).
- [Quality score](QUALITY_SCORE.md), [Reliability](RELIABILITY.md), [Security](SECURITY.md).
- [P0 protocol and limitations](architecture.md).
- [Agent instructions](../AGENTS.md).

RepoFoundry generated index regions are projections: use the official designctl/epctl commands to create IDs, update statuses, rebuild indexes and archive evidence. Do not turn planned features into implementation claims.
