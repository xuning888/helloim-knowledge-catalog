---
type: Service
title: Message
description: 消息逻辑服务，负责消息持久化、离线消息存储和 Kafka 消息发布
resource: https://github.com/xuning888/helloIM/tree/main/helloIm-message
tags: [message, persistence, offline, kafka, service, core]
timestamp: 2026-06-25T00:00:00Z
---

Message 是消息处理的核心逻辑层。它从 Kafka 消费 Dispatch 投递的上行消息，完成持久化、离线存储后，将消息重新发布到 Kafka PUSH topic 供 Delivery 消费。

## 端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 8084 | HTTP | Web 管理端点 |
| 28805 | Dubbo/gRPC | 服务间通信 |

## 核心职责

### 消息持久化

```
Kafka → Message 消费
  → Store.SaveMessage(chatMessage)  // MySQL 持久化
  → Redis INCR serverSeq:{chatId}   // 分配 serverSeq
  → 更新 Chatlist 的 lastMessage
```

### 离线消息

```
→ Redis ZADD "offline:{uid}:{chatId}" score=serverSeq member=msgJson
→ ZREMRANGEBYRANK 保留最近 100 条（夜间定时任务）
```

### Kafka 发布

```
→ Kafka PUSH topic: key 按分区策略，同一个 Chat 的消息保证有序
→ Delivery 消费
```

## 消息处理流程

```
Message 接收 → 
  1. Store 持久化（MySQL 分片写入）
  2. 分配 serverSeq（Redis INCR）
  3. 离线存储（Redis ZSet ZADD）
  4. Chatlist 更新最后消息
  5. Kafka PUSH → Delivery
```

## 依赖

- [Store](services/store/overview.md) — 消息 MySQL 持久化
- [Redis](infrastructure/redis.md) — serverSeq + 离线消息
- [Kafka](infrastructure/kafka.md) — 消息消费与发布
- [Chatlist](services/chatlist/overview.md) — 更新最后消息

## 引用

[1] [helloIm 项目记忆 - 消息链路](https://github.com/xuning888/helloIM)
[2] [离线消息拉取流程](flows/offline-message-flow.md)
