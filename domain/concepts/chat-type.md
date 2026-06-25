---
type: BusinessConcept
title: Chat Type
description: C2C 单聊与 C2G 群聊的定义、差异及其对分片和路由的影响
tags: [chat, c2c, c2g, domain]
timestamp: 2026-06-25T00:00:00Z
---

helloIm 支持两种会话类型，它们在标识方式、分片策略、消息路由上存在本质差异。

## 两种类型

| 维度 | C2C（单聊） | C2G（群聊） |
|------|-----------|-----------|
| **chatId** | `toUserId`（对方用户 ID） | `groupId`（群组 ID） |
| **扩散模式** | 写扩散（每人各自写） | 读扩散（一人写、多人读） |
| **分片键** | `msgFrom % 4` | `groupId % 4` |
| **查询方式** | 双分片 + 归并排序 | 单分片 |
| **Kafka 分区** | `sorted(from,to)` 拼接 Murmur2 | `groupId % partitionSize` |

## 代码体现

```java
// ShardingUtils.shardingFor4 用于 C2C 分片
// chatId 的赋值逻辑在 Chat 创建时确定
if (chatType == C2C) {
    chatId = toUserId;
} else if (chatType == C2G) {
    chatId = groupId;
}
```

## 影响范围

- [分片策略](decisions/sharding-strategy.md)：分片键不同
- [Kafka 分区策略](decisions/kafka-partition.md)：分区 key 不同
- [Chat 实体](domain/entities/chat.md)：chatId 计算规则不同

## 引用

[1] [helloIm 项目记忆 - 数据分片](https://github.com/xuning888/helloIM)
