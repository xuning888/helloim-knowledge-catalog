---
type: ArchitectureDecision
title: Kafka 分区策略
description: C2C 用 Murmur2(sorted(from,to)) 分区、C2G 用 groupId%N 分区，保证同会话有序
tags: [architecture, kafka, partition, ordering, decision]
timestamp: 2026-06-25T00:00:00Z
---

## 背景

IM 消息的核心需求是同一会话内消息严格有序。Kafka 只保证单分区内有序，因此如何选择分区 key 是关键设计决策。

## 决策

**C2C 使用 `Murmur2(sorted(from,to))` 分区，C2G 使用 `groupId % partitionSize` 分区。所有分区策略在 Dispatch 服务执行。**

## 规则

| 场景 | 分区 Key | 算法 | 效果 |
|------|---------|------|------|
| C2C | `sorted(from, to)` 拼接字符串 | Murmur2 → `% partitionSize` | A→B 和 B→A 进同一分区 |
| C2G | `groupId` | `groupId % partitionSize` | 同一群所有消息进同一分区 |
| 单分区 | 不指定 | Kafka 默认 | 随机分配 |

## 理由

- **C2C 双向同一分区**：`sorted(from,to)` 保证 A→B 和 B→A 的消息进同一分区，简化消费逻辑
- **Murmur2 分布均匀**：避免热点分区
- **群聊独立分区**：groupId 取模保证群消息有序，且群之间负载均衡

## 后果

- Kafka 分区数变更时，排序一致性被打破（需要迁移策略）
- 超大群（活跃度极高）可能造成单分区热点
- 需要监控分区内的消息积压（consumer lag）

## 引用

[1] [helloIm 项目记忆 - Kafka 分区策略](https://github.com/xuning888/helloIM)
[2] [Dispatch Service](services/dispatch/overview.md)
[3] [Kafka](infrastructure/kafka.md)
