---
type: BusinessConcept
title: Sharding
description: 数据分片策略：C2C 按 msgFrom%4 双分片查询归并，C2G 按 groupId%4 单分片查询
tags: [sharding, database, domain]
timestamp: 2026-06-25T00:00:00Z
---

helloIm 使用 Vitess 风格的手动分片，将消息数据分布到 4 个数据源中。

## 分片规则

| 场景 | 分片键 | 分片数 | 查询策略 |
|------|--------|--------|---------|
| **C2C 单聊** | `msgFrom % 4` | 4 | 双分片查询 + 归并排序 |
| **C2G 群聊** | `groupId % 4` | 4 | 单分片查询 |

## C2C 双分片查询原理

```
C2C 聊天涉及两个用户 A 和 B
- A 发的消息 → 分片 A%4（A 的 datasource）
- B 发的消息 → 分片 B%4（B 的 datasource）
查询时需要同时查两个分片，再按 serverSeq 归并排序
```

代码位置：`ImMessageRepoImpl.mergeAndLimitMessages`

## C2G 单分片查询原理

```
群聊消息的发送方是任意用户，但接收方是群
- 所有消息 → 分片 groupId%4
只需查询一个分片
```

## 设计意图

- 写操作：每次只写一个分片（简单）
- C2C 读操作：查两个分片（能接受的开销）
- 避免全局扫描：不需要跨 4 个分片全量搜索

## 引用

[1] [helloIm 项目记忆 - 数据分片](https://github.com/xuning888/helloIM)
[2] [分片策略决策](decisions/sharding-strategy.md)
