---
type: Service
title: Dispatch
description: 指令路由服务，解耦接入层与逻辑层，负责 clientSeq 去重和 Kafka 分区路由
resource: https://github.com/xuning888/helloIM/tree/main/helloim-dispatch
tags: [dispatch, routing, service, core]
timestamp: 2026-06-25T00:00:00Z
---

Dispatch 是接入层（Gateway）和逻辑层（Message/Delivery）之间的无状态路由层。它接收 Gateway 发来的上行消息，完成去重和路由后投递到 Kafka。

## 端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 8080 | HTTP | Web 管理端点 |
| 28802 | Dubbo/gRPC | 服务间通信 |

## 核心职责

### clientSeq 去重（第一层去重）

```
Gateway → Dispatch: UpMessageRequest { frame, gateUser, endpoint }
Dispatch: 检查 sendUid + clientSeq 是否已处理
  已处理 → 直接返回 ACK（幂等）
  未处理 → 记录 + 继续路由
```

### Kafka 分区路由

根据 ChatType 选择不同的分区策略，保证同一会话的消息进入同一分区：

```
C2C: key = sorted(from, to) 拼接 → Murmur2 hash → % partitionSize
C2G: key = groupId → groupId % partitionSize
```

### 会话管理事件

处理 Auth（认证）、Logout（登出）等控制面事件，通知 Session 服务更新路由表。

## 依赖

- [Gateway](services/gateway/overview.md) — 上行消息来源
- [Kafka](infrastructure/kafka.md) — 消息投递目标
- [Session](services/session/overview.md) — 认证/登出时更新路由表

## 引用

[1] [helloIm 项目记忆 - 投递语义](https://github.com/xuning888/helloIM)
[2] [Kafka 分区策略](decisions/kafka-partition.md)
