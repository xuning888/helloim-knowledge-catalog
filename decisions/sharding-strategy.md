---
type: ArchitectureDecision
title: 分片策略
description: C2C 按 msgFrom%4 双分片、C2G 按 groupId%4 单分片，Store 服务封装分片逻辑
tags: [architecture, sharding, database, decision]
timestamp: 2026-06-25T00:00:00Z
---

## 背景

IM 消息量巨大，单表无法承载。需要分库分表扩展写入和存储能力，同时保持查询效率。

## 决策

**使用手动分片（4 数据源），C2C 按 msgFrom%4 写入、双分片查询归并；C2G 按 groupId%4 写入、单分片查询。**

## 分片规则

| 场景 | 分片键 | 分片数 | 写入 | 查询 |
|------|--------|--------|------|------|
| C2C | `msgFrom % 4` | 4 | 单分片 | 双分片 + 归并排序 |
| C2G | `groupId % 4` | 4 | 单分片 | 单分片 |

## 理由

- **C2C 写入简单**：发送方消息只写自己的分片
- **C2C 查询可接受**：需要查 A 和 B 两个分片，但只需合并两个结果集
- **不需要跨分片事务**：每条消息独立，不依赖其他分片
- **Store 封装**：业务层不需要知道分片细节，未来换 DB 只改 Store
- **未来可平滑扩容**：4 → 8 → 16 分片，一致性 hash 迁移

## 代价

- C2C 查询跨两个分片，需要归并排序（`ImMessageRepoImpl.mergeAndLimitMessages`）
- 分片数固定 4，不能动态增减（未来需要一致性 hash 解决）
- 某些查询（如全局搜索）可能跨所有分片（目前不支持）

## 代码位置

```java
// ShardingUtils.shardingFor4(uid)
public static int shardingFor4(long uid) {
    return (int) (Math.abs(uid) % 4);
}

// ImMessageRepoImpl.mergeAndLimitMessages
// 双分片结果按 serverSeq 归并排序，取前 N 条
```

## 引用

[1] [helloIm 项目记忆 - 数据分片](https://github.com/xuning888/helloIM)
[2] [Sharding 概念](domain/concepts/sharding.md)
[3] [Store Service](services/store/overview.md)
