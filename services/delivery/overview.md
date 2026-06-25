---
type: Service
title: Delivery
description: 消息分发服务，查询用户路由表后将消息通过 gRPC 投递到目标 Gateway
resource: https://github.com/xuning888/helloIM/tree/main/helloIm-delivery
tags: [delivery, routing, push, service, core]
timestamp: 2026-06-25T00:00:00Z
---

Delivery 是消息链路的"最后一公里"。它从 Kafka 消费 Message 服务发布的 PUSH 消息，查询 Session 路由表确定目标 Gateway，再通过 gRPC 将消息推送到 Gateway。

## 端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 8085 | HTTP | Web 管理端点 |
| 28809 | Dubbo/gRPC | 服务间通信 |

## 核心职责

### 路由查询

```
Kafka PUSH 消息到达
  → 提取 msgTo（接收方）
  → Session.MultiGetSession([msgTo])  // 查 Redis 路由表
  → 获得目标 Gateway Endpoint
```

### 消息投递

```
→ Gateway.DownMsgService.PushMessage(frame, users, needAck)
→ 或 Gateway.DownMsgService.BatchPushMessage(payloads) // 批量模式降低 RPC
→ Gateway 写入飞行队列，等待客户端 ACK
```

### 离线用户处理

```
Session 查询无结果（用户离线）
  → 消息已存入离线队列（Message 服务完成）
  → 用户上线后通过 pullOfflineMsg 拉取
```

### BatchPush 优化

一次 RPC 推送多条消息到同一个 Gateway，减少网络往返。
设计文档：[Batch Push 设计](https://github.com/xuning888/helloIM/blob/main/docs/superpowers/specs/2026-06-22-delivery-endpoint-batch-push-design.md)

## 依赖

- [Kafka](infrastructure/kafka.md) — PUSH 消息来源
- [Session](services/session/overview.md) — 查询用户路由表
- [Gateway](services/gateway/overview.md) — 消息投递目标

## 引用

[1] [helloIm 项目记忆 - 消息链路](https://github.com/xuning888/helloIM)
[2] [C2C 消息流转](flows/c2c-message-flow.md)
