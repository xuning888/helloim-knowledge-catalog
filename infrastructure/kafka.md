---
type: Infrastructure
title: Kafka
description: 消息队列中间件，C2C Topic + PUSH Topic 解耦服务，按会话分区保证严格有序
tags: [kafka, infrastructure, message-queue]
timestamp: 2026-06-25T00:00:00Z
---

Kafka 是 helloIm 消息链路的中心枢纽，连接 Dispatch → Message → Delivery 三个服务。

## 用途

| Topic | 生产者 | 消费者 | 说明 |
|-------|--------|--------|------|
| C2C Topic | Dispatch | Message | 上行消息（已去重、已路由） |
| PUSH Topic | Message | Delivery | 下行消息（已持久化、已分配 serverSeq） |

## 分区策略

```
C2C: key = sorted(from, to) 拼接字符串
     → Murmur2 hash → % partitionSize
C2G: key = groupId
     → groupId % partitionSize
```

**核心约束**：同一会话所有消息进入同一分区，保证严格有序。

## 消费语义

- at-least-once（消息可能重复）
- 依赖上层去重（Dispatch clientSeq + MySQL msgId UNIQUE + 客户端 msgId）

## 部署

```yaml
# deploy-dev/docker-compose.yml
kafka:
  image: bitnami/kafka:2.8.0
```

## 引用

[1] [helloIm 项目记忆 - Kafka 分区策略](https://github.com/xuning888/helloIM)
[2] [Kafka 分区决策](decisions/kafka-partition.md)
