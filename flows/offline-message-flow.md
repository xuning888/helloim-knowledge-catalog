---
type: DataFlow
title: 离线消息拉取
description: Redis ZSet 热数据 + MySQL 冷数据 + serverSeq 补洞策略，实现冷热分离的离线消息拉取
tags: [offline, message, redis, mysql, flow]
timestamp: 2026-06-25T00:00:00Z
---

helloIm 采用冷热分离策略处理离线消息——热数据在 Redis ZSet 中快速访问，冷数据在 MySQL 中按需补洞。

## 离线消息写入

当 Delivery 发现目标用户不在线时：

```
Message 服务 → Redis ZADD "offline:{uid}:{chatId}" score=serverSeq member=msgJson
  → ZREMRANGEBYRANK 保留最近 100 条（夜间定时任务）
  → 第 101 条自动淘汰
```

## 离线消息拉取流程

```
[Client 重连上线]
  │
  ├─ 1. 获取当前 Chat 的 serverSeq（从会话列表获取最新值）
  │
  ├─ 2. 拉取离线消息
  │     GET /message/pullOfflineMsg?chatId=X&minServerSeq=上次看到的seq&maxServerSeq=最新seq
  │       │
  │       ▼
  │     Message 服务：
  │       ├─ Redis ZRANGEBYSCORE "offline:{uid}:{chatId}" minSeq maxSeq
  │       │   └─ Redis 中有 → 直接返回（热数据命中）
  │       │
  │       └─ Redis 中不全 → MySQL SelectMessageByServerSeqs 补洞
  │           └─ 单次最多补 50 条（防 DB 打爆）
  │           └─ 剩余缺口由客户端多次拉取
  │
  ├─ 3. 客户端合并消息
  │     按 serverSeq 排序 → 去重 → 展示
  │
  └─ 4. 如有剩余缺口 → 客户端再次拉取（循环至无缺口）
```

## 冷热分离设计

| | Redis（热） | MySQL（冷） |
|------|-----------|-----------|
| **存储** | ZSet，score=serverSeq | 全量消息表 |
| **容量** | 最多 100 条/会话 | 全量 |
| **访问速度** | O(log N) | 索引查询 |
| **清理策略** | ZREMRANGEBYRANK 定时清理 | 不清理 |
| **作用** | 快速返回最近消息 | 按需补洞 |

## 设计意图

- **Redis 不够 → MySQL 补**：而不是 Redis 存全量离线消息（内存成本）
- **单次最多 50 条**：防止大批量 serverSeq IN 查询打爆 MySQL
- **客户端多拉几次**：分散 DB 压力，用客户端 round-trip 换取 DB 负载均衡

## 引用

[1] [helloIm 项目记忆 - 离线消息策略](https://github.com/xuning888/helloIM)
[2] [Message Service](services/message/overview.md)
[3] [Store Service](services/store/overview.md)
