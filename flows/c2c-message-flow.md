---
type: DataFlow
title: C2C 消息流转
description: 单聊消息完整链路：客户端 → Gateway → Dispatch → Kafka → Message → Kafka → Delivery → Gateway → 客户端
tags: [c2c, message, flow, core]
timestamp: 2026-06-25T00:00:00Z
---

C2C（单聊）消息从发送到接收经历 7 个环节，跨越 5 个服务。

## 完整链路

```
[Client A] ──TCP──▶ [Gateway A]
                        │  帧解析（ProtoBuf 反序列化）
                        │  提取 cmdId=C2C_SEND
                        │  封装 UpCmdEvent
                        ▼
                    [Dispatch]
                        │  clientSeq 去重（sendUid + clientSeq）
                        │  Kafka 分区路由
                        │  key = sorted(A,B) → Murmur2 → % partitionSize
                        ▼
                    [Kafka C2C Topic]
                        │  同一会话所有消息进同一分区（严格有序）
                        ▼
                    [Message]
                        │  1. Store.SaveMessage → MySQL 分片写入
                        │  2. Redis INCR serverSeq:{chatId}
                        │  3. Redis ZADD offline:{uid}:{chatId}（离线队列）
                        │  4. Chatlist 更新 lastMessage
                        │  5. Kafka PUSH Topic
                        ▼
                    [Kafka PUSH Topic]
                        ▼
                    [Delivery]
                        │  Session.MultiGetSession([ClientB])
                        │  找到目标 Gateway B
                        │  Gateway.BatchPushMessage(frame, needAck=true)
                        ▼
                    [Gateway B]
                        │  写入飞行队列（RetryQueue / InFlightPqueue）
                        │  TCP 写出
                        ▼
[Client B] ◀──TCP── 收到 Push 消息
                        │  msgId 去重（第三层去重）
                        │  发送 ACK（从飞行队列移除）
```

## 各环节职责

| 环节 | 服务 | 关键操作 |
|------|------|---------|
| ① 帧解析 | Gateway | ProtoBuf 反序列化，提取 cmdId，路由到 Handler |
| ② 去重路由 | Dispatch | clientSeq 去重，Kafka 分区路由 |
| ③ 消息队列 | Kafka | 分区有序，生产消费解耦 |
| ④ 持久化 | Message | MySQL 存储 + Redis serverSeq + 离线队列 |
| ⑤ 分发 | Delivery | 查路由表 + gRPC 推送到 Gateway |
| ⑥ 投递 | Gateway | 飞行队列重试 + TCP 写出 |
| ⑦ 接收 | Client | msgId 去重 + 按 serverSeq 排序展示 |

## 投递语义

| 消息类型 | 走飞行队列？ | 语义 |
|---------|------------|------|
| 普通 C2C 消息 | 是 | at-least-once |
| 离线消息 | 是 | at-least-once |
| 心跳 ACK | 否 | at-most-once |

由 gRPC `DownMsgService` 的 `needAck` 字段控制。

## 去重三层

1. **Dispatch 层**：`sendUid + clientSeq` → 防重放
2. **MySQL 层**：`msgId` UNIQUE 约束 → 防重复存储
3. **客户端层**：`msgId` 去重 → 防重复展示

## 引用

[1] [helloIm 项目记忆 - 消息链路](https://github.com/xuning888/helloIM)
[2] [Gateway Service](services/gateway/overview.md)
[3] [Dispatch Service](services/dispatch/overview.md)
[4] [Message Service](services/message/overview.md)
[5] [Delivery Service](services/delivery/overview.md)
