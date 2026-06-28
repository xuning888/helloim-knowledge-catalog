---
type: Reference
title: Type Registry
description: 本 OKF Bundle 使用的自定义 type 值及其含义
tags: [meta, type-registry]
timestamp: 2026-06-25T00:00:00Z
---

OKF 规范不注册 type 值，但本 Bundle 内部对 type 有统一约定。以下 type 供本 Bundle 内所有概念文档使用。

# 本 Bundle 的 type 约定

| type | 含义 | 适用场景 | 目录位置 |
|------|------|---------|---------|
| `BusinessEntity` | 业务实体 — 有名词、有状态、有唯一标识的核心领域对象 | 领域模型中的实体 | `domain/entities/` |
| `BusinessConcept` | 业务概念 — 跨实体的抽象规则、机制、策略 | 不属于任何单一实体的通用概念 | `domain/concepts/` |
| `Service` | 微服务 — 独立部署的运行单元，有端口、有依赖、有 gRPC 接口 | 项目的每个服务模块 | `services/<name>/` |
| `DataFlow` | 数据/消息流 — 跨多个服务的完整交互链路 | 消息流程、请求链路 | `flows/` |
| `Infrastructure` | 基础设施 — 项目依赖的中间件、数据库、配置中心 | Kafka、Redis、MySQL、ZK | `infrastructure/` |
| `ArchitectureDecision` | 架构决策记录（ADR） — 重要的技术取舍及理由 | 关键设计选择 | `decisions/` |
| `Reference` | 外部引用 — 不直接属于本项目的知识 | 客户端、部署、实施指南、元文档 | `references/` |

# 消费端指南

本 Bundle 的消费端（Agent 或人类）应按以下方式处理 type：

- 已知 type → 按上表理解文档语义
- 未知 type → 按 OKF 规范要求，视为泛型概念，不拒绝
- 新增 type → 应同步更新本文档

# 引用

[1] [OKF v0.1 规范 §4.1](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md#41-frontmatter)
