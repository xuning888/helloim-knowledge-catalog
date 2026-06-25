---
type: Infrastructure
title: Redis
description: 内存数据库，承担 Session 路由表、离线消息 ZSet、serverSeq 全局递增三项职责
tags: [redis, infrastructure, session, offline, server-seq]
timestamp: 2026-06-25T00:00:00Z
---

Redis 在 helloIm 中承担三项核心职责，每一项对数据结构和 TTL 策略有不同要求。

## 用途

### 1. Session 路由表

```
Key:   "session:{uid}"
Value: GatewayInfo JSON {host, port, gateType}
TTL:   24 小时（每次 saveSession 刷新）
Ops:   SET GET DEL → O(1)
```

### 2. 离线消息 ZSet

```
Key:    "offline:{uid}:{chatId}"
Member: msgJson（JSON 序列化的消息）
Score:  serverSeq
TTL:    不设（依赖 ZREMRANGEBYRANK 定时清理）
Ops:    ZADD ZRANGEBYSCORE ZREMRANGEBYRANK
容量:   最多 100 条/会话
```

### 3. serverSeq 全局计数

```
Key:  "serverSeq:{chatId}"
Ops:  INCR（原子递增）
值:   当前 Chat 的最大 serverSeq
```

## 数据流

```
Message 服务:
  INCR serverSeq:{chatId}       → 分配新 serverSeq
  ZADD offline:{uid}:{chatId}   → 写入离线队列
  ZREMRANGEBYRANK (定时)         → 清理超出 100 条的消息

Session 服务:
  SET session:{uid} {GatewayInfo} EX 86400  → 写路由表
  GET session:{uid}                          → 查路由表
  DEL session:{uid}                          → 移除路由
```

## 引用

[1] [helloIm 项目记忆 - Session TTL / 离线消息策略](https://github.com/xuning888/helloIM)
[2] [离线消息拉取流程](flows/offline-message-flow.md)
