---
type: BusinessConcept
title: Server Sequence
description: 服务端全局递增消息序号，通过 Redis INCR 生成，每个 Chat 独立，保证同一会话内消息有序
tags: [server-seq, message, ordering, domain]
timestamp: 2026-06-25T00:00:00Z
---

`serverSeq` 是 helloIm 保证消息顺序的核心机制。它由服务端在消息持久化时分配，全局递增，每个 Chat 独立计数。

## 生成方式

```
Redis INCR "serverSeq:{chatId}" → 分配 serverSeq → 写入消息 → 返回给发送方
```

## 用途

| 场景 | 用法 |
|------|------|
| **消息排序** | 客户端按 serverSeq 升序展示消息 |
| **去重** | 配合 msgId 双重去重 |
| **离线补洞** | 客户端发现 seq 缺口 → MySQL 按 seq 范围查询补全 |
| **会话列表** | Chat 列表显示最后一条消息时依赖最大 serverSeq |

## 关键约束

- 每个 Chat 独立计数（不共享序列）
- 严格递增，不回退
- Reids 故障 → 消息服务降级

## 与 clientSeq 的区别

| | serverSeq | clientSeq |
|------|-----------|-----------|
| **分配方** | 服务端（Message 服务） | 客户端 |
| **作用域** | 每个 Chat | 每个发送方 |
| **用途** | 会话内消息排序 | Dispatch 层去重 |

## 引用

[1] [helloIm 项目记忆 - serverSeq](https://github.com/xuning888/helloIM)
